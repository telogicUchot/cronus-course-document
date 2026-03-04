# Domain Service Context — Walkthrough

> EQXJS Framework จัดการ logging, session tracking, และ context propagation ยังไง

---

## Overview

`DomainServiceContext` คือ **หัวใจ** ของ framework — เป็นตัวกลางที่เชื่อม:

```
Request เข้ามา
    ↓
Interceptor สร้าง context (session, transaction, logger) อัตโนมัติ
    ↓
ทุก layer ใช้ context เดียวกัน → log ผูกกันด้วย sessionId + transactionId
    ↓
FlushSummaryLog ส่ง summary log ตอนจบ
```

### Services ที่อยู่ใน Context

| Service | หน้าที่ | ใช้ที่ไหน |
|---------|---------|-----------|
| `CustomLoggerService` | เขียน detail log (info/debug/error) | ทุก layer |
| `FlushSummaryLog` | flush summary log ตอนจบ request | Manager |
| `MessageContextService` | เก็บ session/transaction/headers | Manager, Service |
| `FrameworkUtilService` | สร้าง HTTP headers สำหรับ outbound call (session tracking) | BaseExternalService |
| `MaskingService` | mask ข้อมูลอ่อนไหว (เบอร์, บัตร, email) | Logger |
| `GracefulShutdownService` | จัดการ shutdown ไม่ให้ message หาย | main.ts |

---

## Request Lifecycle

### REST Request

```
Client → POST /api/example
          ↓
   @HttpEntryPoint('createExample')         ← ตั้งชื่อ event
   @UseInterceptors(RestInterceptor)        ← framework สร้าง context
          ↓
   RestInterceptor:
     1. สร้าง sessionId + transactionId
     2. init Logger (appName, componentName, timestamp)
     3. init MessageContext (headers → session → useCase)
     4. Log CONSUMING (บันทึก request เข้ามา)
     5. Start timer
          ↓
   Controller → Manager → Service → Repository
                                      ↓
                              ทุก layer ใช้ Logger/MessageContext ตัวเดียวกัน
          ↓
   Manager: FlushSummaryLog.flush()         ← ส่ง summary log
```

### Kafka Event

```
Kafka → Message เข้ามา
          ↓
   @EntryPoint('topic-example')             ← ตั้งชื่อ event
   @UseInterceptors(AppInterceptor)         ← framework สร้าง context
          ↓
   AppInterceptor:
     1. Extract headers จาก Kafka message
     2. init Logger + MessageContext (ต่อ session จาก producer)
     3. Log CONSUMING
     4. GracefulShutdownService.setMessageProcessingState()
          ↓
   Controller → Manager → Service → Producer
          ↓
   Manager: FlushSummaryLog.flush()
   GracefulShutdownService.setMessageProcessedState()
```

---

## Logger Actions (12 ประเภท)

```typescript
import { LoggerAction, DBActionEnum } from '@rationalization/common-lib';
```

| Action | เมื่อไหร่ | ใครเรียก |
|--------|----------|---------|
| `CONSUMING` | request/event เข้ามา | Interceptor (auto) |
| `INBOUND` | เริ่มประมวลผล | CustomRestInterceptor / AppInterceptor (auto) |
| `APP_LOGIC` | logic ภายใน | Service |
| `HTTP_REQUEST` | เรียก API ภายนอก | BaseExternalService (auto) |
| `HTTP_RESPONSE` | ได้ response กลับ | BaseExternalService (auto) |
| `DB_REQUEST` | query database | BaseMongoRepository (auto) |
| `DB_RESPONSE` | ได้ผลลัพธ์จาก DB | BaseMongoRepository (auto) |
| `PRODUCING` | ส่ง Kafka message | BaseKafkaProducer (auto) |
| `PRODUCED` | ส่งสำเร็จ | BaseKafkaProducer (auto) |
| `OUTBOUND` | ตอบ response กลับ | CustomRestInterceptor (auto) |
| `EXCEPTION` | error เกิดขึ้น | Manager (catch) |
| `SYSTEM` | system-level event | main.ts, shutdown |

### ตัวอย่างการใช้

```typescript
// INBOUND + OUTBOUND → auto จาก CustomRestInterceptor (ไม่ต้องเรียกเอง)

// Service
this.logger.info(LoggerAction.APP_LOGIC('validate order'), { status });

// Manager (ตอนจบ — flush summary เท่านั้น)
this.summaryFlush.flush();

// Manager (error)
this.logger.error(LoggerAction.EXCEPTION('handleCreateOrder failed'), error.message, error.stack);
this.summaryFlush.flushError(error);
```

---

## Session Tracking — Log ผูกกันยังไง

### ทุก log ใน 1 request จะมี field เดียวกัน:

```json
{
  "sessionId": "sid-20260224-abc123",
  "transactionId": "txn-20260224-def456",
  "useCase": "createOrder",
  "action": "[INBOUND]",
  "actionDescription": "handleCreateOrder",
  "timestamp": "2026-02-24T12:00:00.000Z"
}
```

### Cross-service tracking (Kafka)

```
Service A                          Service B
─────────                          ─────────
INBOUND                            
APP_LOGIC                          
PRODUCING ──── Kafka ──────────►   CONSUMING  ← ได้ sessionId ต่อ!
                                   INBOUND
                                   APP_LOGIC
                                   OUTBOUND
```

`MessageContextService` ฝัง `sessionId` + `transactionId` ใน Kafka headers → Service B อ่านต่อ

### Cross-service tracking (HTTP)

```
Service A                          External API
─────────                          ────────────
INBOUND                            
HTTP_REQUEST ────── HTTP ────────►  (request)
             ◄────── HTTP ────────  (response)
HTTP_RESPONSE                      
OUTBOUND                           
```

`BaseExternalService` จะฝัง `sessionId` + `transactionId` ใน HTTP headers อัตโนมัติ → External API ที่ใช้ EQXJS เหมือนกันจะ **ต่อ session** ได้

---

## Data Masking

```typescript
import { MaskingType } from '@rationalization/common-lib';

// mask เบอร์โทร
this.logger.info(LoggerAction.APP_LOGIC('customer info'), customerData, [
  { maskingType: MaskingType.msisdn, maskingField: 'phoneNumber' },
  { maskingType: MaskingType.idCard, maskingField: 'citizenId' },
]);
// log output: phoneNumber = "066****864", citizenId = "1-10XX-XXXXX-XX-X"
```

| MaskingType | ตัวอย่าง |
|-------------|---------|
| `msisdn` | `066****864` |
| `creditCard` | `4532-XXXX-XXXX-1234` |
| `idCard` | `1-10XX-XXXXX-XX-X` |
| `email` | `us***@gmail.com` |
| `bankAccount` | `XXX-X-X1234-X` |
| `full` | `**********` |

---

## Graceful Shutdown

```typescript
// main.ts
setupGracefulShutdown({
  app,
  signals: ['SIGTERM', 'SIGINT'],
  gracefulShutdownTimeout: 30000,
  circuitBreakerTimeout: 10000,
});
```

### Flow:

```
SIGTERM
  ↓ GracefulShutdownService
  ↓ Health = UNHEALTHY (K8s หยุดส่ง traffic)
  ↓ รอ processing messages จบ (max 30s)
  ↓ Disconnect Kafka consumer
  ↓ Close MongoDB connections
  ↓ process.exit(0)
```

### Memory Circuit Breaker:

```
Memory > 80% upper threshold
  ↓ Pause Kafka consumer (หยุดรับ message)
  ↓ รอจน memory < 70% lower threshold
  ↓ Resume Kafka consumer
```

---

## Quick Reference: ใครเรียกอะไร

```
Controller:  @EntryPoint / @HttpEntryPoint      ← ตั้งชื่อ event
             @UseInterceptors(AppInterceptor)    ← Kafka
             @UseInterceptors(RestInterceptor)   ← REST

Manager:     this.messageContext.updateMessageProperties()
             this.logger.info(LoggerAction.INBOUND(...))
             this.logger.info(LoggerAction.OUTBOUND(...))
             this.summaryFlush.flush()
             this.summaryFlush.flushError(error)

Service:     this.logger.info(LoggerAction.APP_LOGIC(...))

Repository:  this.withLogging(DBActionEnum.READ, fn)   ← auto DB_REQUEST/DB_RESPONSE

ExtService:  this.callApi(cmd, configPath, data)        ← auto HTTP_REQUEST/HTTP_RESPONSE

Producer:    this.publish(data, topic)                   ← auto PRODUCING/PRODUCED
```

---

## Error Handling Pattern

> **หลักการ:** Manager catch block ทำ 2 อย่าง — (1) structured log ผ่าน `flushError` (2) unified response ผ่าน `buildErrorResponse`
>
> `AllExceptionsFilter` เป็นแค่ safety net สำหรับ error ที่หลุดออกมา (เช่น Guard rejects)

### Manager Pattern

```typescript
import { HttpException, HttpStatus, Injectable } from '@nestjs/common';
import { FlushSummaryLog, buildSuccessResponse, buildErrorResponse, ResultCodes } from '@rationalization/common-lib';

@Injectable()
export class OrderManager {
  constructor(
    private readonly summaryFlush: FlushSummaryLog,
    private readonly orderService: OrderService,
  ) {}

  async handleGetOrders(request: Request, response: Response): Promise<void> {
    try {
      const result = await this.orderService.getOrders();
      response.json(buildSuccessResponse(ResultCodes.SUCCESS, result));
      this.summaryFlush.flush();                      // ← structured log (สำเร็จ)
    } catch (error) {
      this.summaryFlush.flushError(error);            // ← structured log (error)
      this.sendErrorResponse(response, error);        // ← unified JSON to client
    }
  }

  /** reuse across all handlers */
  private sendErrorResponse(response: Response, error: unknown): void {
    const status = error instanceof HttpException
      ? error.getStatus()
      : HttpStatus.INTERNAL_SERVER_ERROR;

    const message = error instanceof HttpException
      ? (error.getResponse() as Record<string, unknown>)?.message ?? error.message
      : error instanceof Error ? error.message : 'Unknown error';

    response.status(status).json(
      buildErrorResponse(status, String(message)),
    );
  }
}
```

### Error Flow

```
Guard error (no token) → AllExceptionsFilter → unified 401 JSON
Manager error          → catch → flushError + sendErrorResponse
Service error          → throws → Manager catch handles it
```

---

## Unified API Response

ทุก endpoint ใช้ format เดียวกัน — TMF-based result codes + Thai messages

### Success

```typescript
import { buildSuccessResponse, ResultCodes } from '@rationalization/common-lib';

response.json(buildSuccessResponse(ResultCodes.SUCCESS, data));
// สำหรับ POST 201:
response.status(201).json(buildSuccessResponse(ResultCodes.CREATED, data));
```

```json
{
  "resultCode": "RAT20000-0-200-0-0",
  "resultDescription": "Success",
  "developerMessage": "",
  "data": { "subscriberId": "SUB001", "packageId": "PKG-PREMIUM" }
}
```

### Error

```typescript
import { buildErrorResponse } from '@rationalization/common-lib';

response.status(404).json(buildErrorResponse(404, 'Order not found'));
```

```json
{
  "resultCode": "RAT40400-0-404-0-0",
  "resultDescription": "Resource not found",
  "developerMessage": "Order not found",
  "data": {
    "message": "ไม่พบข้อมูลที่ร้องขอ",
    "messageList": []
  }
}
```

### Result Codes

| Code | HTTP | Description |
|---|---|---|
| `ResultCodes.SUCCESS` | 200 | สำเร็จ |
| `ResultCodes.CREATED` | 201 | สร้างข้อมูลสำเร็จ |
| `ResultCodes.BAD_REQUEST` | 400 | ข้อมูลไม่ถูกต้อง |
| `ResultCodes.UNAUTHORIZED` | 401 | ไม่มีสิทธิ์เข้าถึง |
| `ResultCodes.NOT_FOUND` | 404 | ไม่พบข้อมูล |
| `ResultCodes.INTERNAL_ERROR` | 500 | ระบบขัดข้อง |

---

## Auth Guard

ทุก controller ใช้ `@UseGuards(AuthGuard)` เพื่อ validate `x-authorization` header

```typescript
import { UseGuards } from '@nestjs/common';
import { AuthGuard } from '@rationalization/common-lib';

@Controller('orders')
@UseGuards(AuthGuard)                    // ← ใส่ที่ class level
@UseInterceptors(CustomRestInterceptor)
export class OrderController { ... }
```

### Config (local.config.yaml)

```yaml
app:
  auth-token: "local-dev-token"    # ← Guard จะ match กับค่านี้
```

### Test

```bash
# ❌ 401 — no token
curl http://localhost:3080/orders

# ✅ 200 — valid token
curl -H "x-authorization: local-dev-token" http://localhost:3080/orders
```

---

## Package Registry

ทั้ง `@rationalization/common-lib` publish ที่ **GitLab Package Registry**

### Setup (project ที่ต้องการ install)

สร้าง `.npmrc` ที่ root (อย่า commit — ใส่ `.gitignore`):

```
@rationalization:registry=https://gitlab.entro-lab.com/api/v4/packages/npm/
//gitlab.entro-lab.com/api/v4/packages/npm/:_authToken=<GITLAB_TOKEN>
```

### Install

```bash
npm install @rationalization/common-lib
```

### Token

สร้าง GitLab Personal Access Token (scope: `api`) ที่:
> GitLab → User Settings → Access Tokens

---

## Release Workflow (สำหรับ dev ผู้ดูแล lib)

ใช้ `release-it` สำหรับ version bump + tag + publish

```bash
cd rationalization-common-lib

# 1. แก้โค้ด + commit ปกติ
git add . && git commit -m "feat: add new utility"

# 2. Release (interactive)
npm run release
```

`release-it` ทำให้อัตโนมัติ:
1. ✅ `npm run build` (tsc)
2. ✅ Bump version ใน `package.json`
3. ✅ Commit `"chore: release vX.Y.Z"`
4. ✅ Create git tag `vX.Y.Z`
5. ✅ Push commit + tag
6. ✅ `npm publish` ไป GitLab registry

### Version Strategy

```bash
npm run release -- --patch    # 0.0.1 → 0.0.2  (bug fix)
npm run release -- --minor    # 0.0.2 → 0.1.0  (new feature)
npm run release -- --major    # 0.1.0 → 1.0.0  (breaking change)
npm run release -- --preRelease=dev  # 0.0.1-dev.0 → 0.0.1-dev.1
```

---

## สร้าง Service ใหม่ — Step by Step

### 1. Clone template

```bash
git clone https://gitlab.entro-lab.com/rationalization/rationalization-template-service.git my-new-service
cd my-new-service && rm -rf .git && git init
```

### 2. Setup .npmrc

```bash
echo '@rationalization:registry=https://gitlab.entro-lab.com/api/v4/packages/npm/
//gitlab.entro-lab.com/api/v4/packages/npm/:_authToken=<TOKEN>' > .npmrc
echo '.npmrc' >> .gitignore
```

### 3. Install dependencies

```bash
npm install
```

### 4. Config (.env + config.yaml)

```bash
# .env
DATABASE_URL=mongodb://localhost:27017/?directConnection=true
DATABASE_NAME=my_service_db
```

```yaml
# assets/config/local.config.yaml
app:
  name: "my-new-service"
  component-name: "resource.my-new-service"
  auth-token: "local-dev-token"
```

### 5. สร้าง Module ใหม่

```
src/modules/product/
├── controllers/
│   └── product.controller.ts     ← REST endpoints
├── managers/
│   └── product.manager.ts        ← orchestrate + error handling + flush
├── services/
│   └── product.service.ts        ← business logic + DB
├── dtos/
│   └── create-product.dto.ts     ← validation (class-validator)
└── product.module.ts             ← NestJS module
```

#### Controller

```typescript
@ApiTags('Product')
@Controller('products')
@UseGuards(AuthGuard)
@UseInterceptors(CustomRestInterceptor)
export class ProductController {
  constructor(private readonly manager: ProductManager) {}

  @CustomHttpEntryPoint('getProducts')
  @Get()
  async getProducts(@Req() req: Request, @Res() res: Response) {
    await this.manager.handleGetProducts(req, res);
  }
}
```

#### Manager

```typescript
@Injectable()
export class ProductManager {
  constructor(
    private readonly summaryFlush: FlushSummaryLog,
    private readonly productService: ProductService,
  ) {}

  async handleGetProducts(request: Request, response: Response) {
    try {
      const result = await this.productService.getProducts();
      response.json(buildSuccessResponse(ResultCodes.SUCCESS, result));
      this.summaryFlush.flush();
    } catch (error) {
      this.summaryFlush.flushError(error);
      // sendErrorResponse (same pattern as OrderManager)
    }
  }
}
```

#### Schema (Mongoose)

```typescript
@Schema({ timestamps: true, collection: 'products' })
export class Product {
  @Prop({ required: true })
  name!: string;

  @Prop({ type: Number, required: true })
  price!: number;
}

export const ProductSchema = SchemaFactory.createForClass(Product);
```

#### Module

```typescript
@Module({
  imports: [
    MongooseModule.forFeature([{ name: Product.name, schema: ProductSchema }]),
  ],
  controllers: [ProductController],
  providers: [ProductManager, ProductService],
})
export class ProductModule {}
```

### 6. Register in AppModule

```typescript
@Module({
  imports: [
    FrameworkModule,
    DatabaseModule.forRoot(),   // Mongoose connection
    ProductModule,              // ← เพิ่มที่นี่
  ],
})
export class AppModule {}
```

### 7. Run

```bash
npm run start:local
```

---

## Project Structure

```
src/
├── main.ts                          ← bootstrap + global filters/pipes
├── app.module.ts                    ← root module (RestModule + ConsumeModule)
├── shared/
│   └── constants/
│       └── topics.ts                ← TopicConsume + TopicProduce (YAML-loaded)
├── database/
│   └── order/
│       ├── order.schema.ts          ← Mongoose schema (collection: 'orders')
│       └── order.repository.ts      ← CRUD wrapper
├── external-services/               ← ESB HTTP clients (ExternalServicesModule)
│   ├── services.module.ts
│   └── esb-atn/
├── producers/                       ← ESB Kafka producers (ProducersModule)
│   ├── producers.module.ts
│   └── esb-atn/
└── modules/
    ├── rest/                        ← REST API example (RestModule)
    │   ├── controllers/
    │   │   └── order.controller.ts   ← REST + Guard + Interceptor
    │   ├── managers/
    │   │   └── order.manager.ts      ← orchestrate + error + flush
    │   ├── services/
    │   │   └── order.service.ts      ← business logic + cache + ESB
    │   ├── dtos/
    │   │   └── create-order.dto.ts   ← class-validator DTO
    │   └── rest.module.ts
    └── consume/                     ← Kafka consumer example (ConsumeModule)
        ├── controllers/
        │   └── registration.controller.ts  ← @EntryPoint + AppInterceptor
        ├── managers/
        │   └── registration.manager.ts     ← try/catch + flush + gracefulShutdown
        ├── services/
        │   └── registration.service.ts     ← ESB HTTP → Redis → MongoDB → Kafka
        └── consume.module.ts
```

