# Rationalization Template Service

Enterprise NestJS microservice template powered by `@eqxjs/stub`.
แต่ละ service clone จาก template นี้ → **1 repo = 1 microservice**

## Domain Services

| Service | Repo | หน้าที่ |
|---------|------|---------|
| **authentication-service** | `rationalization-authentication-service` | Auth, JWT, login/logout, token refresh |
| **portal-service** | `rationalization-portal-service` | Business logic, orders, ESB integration, CRUD |
| **ws-service** | `rationalization-ws-service` | WebSocket real-time push, notification broadcast |

---

## 📚 Reading Order — อ่านตามลำดับนี้

| # | Document | เนื้อหา | เหมาะสำหรับ |
|---|----------|---------|------------|
| 1 | **README.md** (ไฟล์นี้) | Quick start, setup, project overview | ทุกคน |
| 2 | [SYSTEM_ARCHITECTURE.md](SYSTEM_ARCHITECTURE.md) | ภาพรวม architecture, flow diagrams, component relationships | ทุกคน |
| 3 | [DOMAIN_SERVICE_WALKTHROUGH.md](DOMAIN_SERVICE_WALKTHROUGH.md) | Logger, interceptor, error handling, API response, auth guard, สร้าง service ใหม่ | Dev |
| 4 | [CODING_GUIDELINES.md](CODING_GUIDELINES.md) | ESLint rules, naming convention, commit convention, layer pattern | Dev |
| 5 | [TESTING_GUIDELINES.md](TESTING_GUIDELINES.md) | Unit / Integration / E2E test strategy, mock patterns, naming convention | Dev |
| 6 | [BRANCHING_STRATEGY.md](BRANCHING_STRATEGY.md) | Git flow, release process, hotfix strategy | Dev / Lead |

### Shared Libraries

| Library | README | เนื้อหา |
|---------|--------|---------|
| `@rationalization/common-lib` | [README](https://gitlab.entro-lab.com/rationalization/rationalization-common-lib) | Filters, Guards, Interceptors, Base Classes, Database Module |

---

## Quick Start

### 1. Clone และ Install

```bash
git clone <repo-url> my-service
cd my-service

# Setup Git local config (ใช้ชื่อและเมลบริษัท)
git config user.name "Firstname Lastname"
git config user.email "firstname.l@entronica.co.th"
```

### 2. Setup .npmrc (จำเป็น — ต้องทำก่อน npm install)

```bash
cp .npmrc.example .npmrc
# แก้ <GITLAB_TOKEN> → ใส่ Personal Access Token ของตัวเอง
# สร้าง token ที่: GitLab → User Settings → Access Tokens (scope: api)
```

### 3. Install Dependencies

```bash
npm install
```

> 💡 `npm install` จะ install Husky hooks อัตโนมัติ (format + lint + commitlint)

### 4. Setup Environment

```bash
cp .env.example .env
# แก้ค่าตามที่ต้องการ (DATABASE_URL, REDIS_URL, etc.)
```

### 5. Start Local Infra

```bash
docker-compose up -d
```

### 6. Run

```bash
npm run start:local
```

> 💡 เปิด VS Code → กด **Install All** เมื่อ popup แนะนำ extensions

---

## Project Structure

```
src/
├── main.ts                          # Bootstrap + global filters/pipes
├── app.module.ts                    # Root module (RestModule + ConsumeModule)
├── shared/
│   └── constants/
│       └── topics.ts                # TopicConsume + TopicProduce (YAML-loaded)
├── database/
│   └── order/
│       ├── order.schema.ts          # Mongoose schema
│       └── order.repository.ts      # CRUD wrapper
├── external-services/               # ESB HTTP calls (ExternalServicesModule)
│   ├── services.module.ts
│   ├── esb-atn/
│   ├── esb-sky/
│   └── esb-ccsm/
├── producers/                       # ESB Kafka producers (ProducersModule)
│   ├── producers.module.ts
│   ├── esb-atn/
│   ├── esb-sky/
│   └── esb-ccsm/
└── modules/
    ├── rest/                        # REST API example
    │   ├── controllers/
    │   │   └── order.controller.ts   # REST + Guard + Interceptor
    │   ├── managers/
    │   │   └── order.manager.ts      # Orchestrate + error handling + flush
    │   ├── services/
    │   │   └── order.service.ts      # Business logic + cache + ESB
    │   ├── dtos/
    │   │   └── create-order.dto.ts   # class-validator DTO
    │   └── rest.module.ts
    └── consume/                     # Kafka consumer example
        ├── controllers/
        │   └── registration.controller.ts  # @EntryPoint + AppInterceptor
        ├── managers/
        │   └── registration.manager.ts     # try/catch + flush + gracefulShutdown
        ├── services/
        │   └── registration.service.ts     # ESB HTTP → Redis → MongoDB → Kafka
        └── consume.module.ts

assets/
├── config/
│   ├── local.config.yaml            # Local dev config
│   └── dev.config.yaml              # Dev environment config
```

---

## Key Commands

| Command | Description |
|---------|-------------|
| `npm run start:local` | Dev mode with watch |
| `npm run build` | Build for production |
| `npm run lint` | Lint + auto fix |
| `npm run format` | Format all code |
| `npm test` | Run unit tests |
| `npm run test:cov` | Tests with coverage |

---

## Docker Services

| Service | Port | Description |
|---------|------|-------------|
| MongoDB | 27017 | Document database |
| Kafka | 9092 | Message broker (KRaft — Confluent) |
| Kafka UI | 9333 | [localhost:9333](http://localhost:9333) |
| Redis | 6379 | Cache & pub/sub |

---

## Layer Pattern (สำคัญ!)

```
Controller  →  Manager  →  Service  →  Repository / ExternalService / Producer
   │              │            │
   │              │            └── Business logic, DB queries, ESB calls
   │              └── Orchestrate + try/catch + flush + unified response
   └── Route definition + Guard + Interceptor (ห้ามมี business logic)
```

> **Pattern นี้ใช้ทั้ง REST และ Kafka consumer** — ต่างกันแค่ Controller layer

### REST Controller → delegate อย่างเดียว

```typescript
@Controller('orders')
@UseGuards(AuthGuard)                       // ← validate token
@UseInterceptors(CustomRestInterceptor)      // ← init logger context
export class OrderController {
  @CustomHttpEntryPoint('getOrders')
  @Get()
  async getOrders(@Req() req: Request, @Res() res: Response) {
    await this.manager.handleGetOrders(req, res);  // ← delegate
  }
}
```

### Kafka Consumer Controller → delegate อย่างเดียว

```typescript
@Controller()
@UseInterceptors(AppInterceptor)             // ← Kafka context
export class RegistrationController {
  @EntryPoint(TopicConsume.atnRegistrationResponse)  // ← topic จาก YAML
  @UsePipes(new RemoveAtSymbolPipe())
  async handleRegistrationResponse(
    @ToObjectDecorator() data: MessageContextDto,
    @Ctx() context: KafkaContext,
  ) {
    await this.manager.handleRegistrationResponse(data, context);
  }
}
```

### REST Manager → try/catch + unified response + flush

```typescript
async handleGetOrders(req: Request, res: Response) {
  try {
    const result = await this.service.getOrders();
    res.json(buildSuccessResponse(ResultCodes.SUCCESS, result));
    this.summaryFlush.flush();                    // ← structured log
  } catch (error) {
    this.summaryFlush.flushError(error);          // ← error log
    this.sendErrorResponse(res, error);           // ← unified JSON
  }
}
```

### Kafka Consumer Manager → try/catch + flush + graceful shutdown

```typescript
async handleRegistrationResponse(data: MessageContextDto, context: KafkaContext) {
  try {
    await this.registrationService.processRegistrationResponse(data);
    this.summaryFlush.flush();
  } catch (error) {
    this.summaryFlush.flushError(error);
  } finally {
    this.gracefulShutdown.setMessageProcessedState(context);  // ← Kafka only
  }
}
```

### Service → pure business logic

```typescript
async getOrders(): Promise<Order[]> {
  return this.orderRepository.findAll();  // ← ไม่มี Request/Response
}
```

---

## API Response Format

ทุก endpoint ใช้ format เดียวกัน — TMF-based result codes + Thai messages

```typescript
import { buildSuccessResponse, buildErrorResponse, ResultCodes } from '@rationalization/common-lib';

// Success
res.json(buildSuccessResponse(ResultCodes.SUCCESS, data));

// Error
res.status(404).json(buildErrorResponse(404, 'Order not found'));
```

```json
// Success Response
{
  "resultCode": "RAT20000-0-200-0-0",
  "resultDescription": "Success",
  "developerMessage": "",
  "data": { ... }
}

// Error Response
{
  "resultCode": "RAT40400-0-404-0-0",
  "resultDescription": "Resource not found",
  "developerMessage": "Order not found",
  "data": { "message": "ไม่พบข้อมูลที่ร้องขอ", "messageList": [] }
}
```

---

## Commit Convention

ใช้ [Conventional Commits](https://www.conventionalcommits.org/) — Husky + commitlint enforce อัตโนมัติ

```bash
# ✅ ถูกต้อง
git commit -m "feat(order): add create endpoint"
git commit -m "fix(cache): handle redis timeout"
git commit -m "docs: update README"

# ❌ commitlint จะ reject
git commit -m "update code"
```

| Type | ใช้เมื่อ |
|------|---------|
| `feat` | เพิ่ม feature ใหม่ |
| `fix` | แก้ bug |
| `docs` | เปลี่ยน docs |
| `refactor` | Refactor code |
| `chore` | งาน maintenance |
| `test` | เพิ่ม/แก้ test |

## YAML Configuration Guide

> Topic และ API service ทั้งหมดอ่านจาก YAML config — เพิ่ม/แก้ที่ YAML แล้วใช้ได้เลย

### YAML Config Files

```
assets/config/
├── local.config.yaml     ← Local dev
├── dev.config.yaml       ← Dev environment
├── staging.config.yaml   ← Staging
├── prod.config.yaml      ← Production
└── test.config.yaml      ← Unit/integration tests
```

> ⚠️ **ต้องเพิ่มทุก environment** — ถ้าขาดจะ exit ตอน startup

---

### เพิ่ม Kafka Topic (Produce)

**Step 1:** เพิ่มใน YAML ทุก environment

```yaml
# assets/config/local.config.yaml
topics:
  produce:
    atn:
      new-registration-request: "esb.atn.registration.request.v1"
      suspend-sim-request: "esb.atn.sim.suspend.request.v1"     # ← เพิ่ม
```

**Step 2:** เพิ่ม property ใน `src/shared/constants/topics.ts`

```typescript
export const TopicProduce = {
  // ATN
  atnNewRegistrationRequest: config.topics.produce.atn['new-registration-request'],
  atnSuspendSimRequest: config.topics.produce.atn['suspend-sim-request'],  // ← เพิ่ม
  // ...
};
```

**Step 3:** ใช้ใน Producer

```typescript
async requestSuspendSim(data: MessageContextDto): Promise<void> {
  await this.publish(TopicProduce.atnSuspendSimRequest, data);
}
```

> ✅ `ProducersModule` validate ตอน startup อัตโนมัติ — ถ้า topic ไม่มีค่าจะ exit

---

### เพิ่ม Kafka Topic (Consume)

**Step 1:** เพิ่มใน YAML ทุก environment

```yaml
topics:
  consume:
    atn:
      suspend-sim-response: "esb.atn.sim.suspend.response.v1"    # ← เพิ่ม
```

**Step 2:** เพิ่ม property ใน `src/shared/constants/topics.ts`

```typescript
export const TopicConsume = {
  atnRegistrationResponse: config.topics.consume.atn['new-registration-response'],
  atnSuspendSimResponse: config.topics.consume.atn['suspend-sim-response'],  // ← เพิ่ม
};
```

**Step 3:** ใช้ใน Consumer Controller

```typescript
@EntryPoint(TopicConsume.atnSuspendSimResponse)
@UsePipes(new RemoveAtSymbolPipe())
async handleSuspendSimResponse(
  @ToObjectDecorator() data: MessageContextDto,
  @Ctx() context: KafkaContext,
) {
  await this.manager.handleSuspendSimResponse(data, context);
}
```

> ✅ `ConsumeModule` validate ตอน startup อัตโนมัติ — ถ้า topic ไม่มีค่าจะ exit

---

### เพิ่ม ESB API Service

**Step 1:** เพิ่มใน YAML (ต้องมี `url` + `method` เสมอ)

```yaml
api-services:
  esb:
    atn:
      suspend-sim:                                                    # ← เพิ่ม
        url: http://192.168.30.113:3090/esb/atn/v1/suspend-sim
        method: "POST"
        timeout: 30000
        reject-unauthorized: false
```

**Step 2:** เพิ่ม config path ใน `src/external-services/constants/api-paths.ts`

```typescript
export const ESB_API = {
  ATN: {
    SUSPEND_SIM: 'api-services.esb.atn.suspend-sim',  // ← เพิ่ม
  },
};
```

**Step 3:** เพิ่ม method ใน ESB Service

```typescript
async suspendSim(data: { subscriberId: string }): Promise<IEsbResponse<unknown>> {
  return this.callApi('suspendSim', ESB_API.ATN.SUSPEND_SIM, { body: data });
}
```

> ✅ `ExternalServicesModule` validate ตอน startup — ต้องมี `url` และ `method` ทุก endpoint

---

### สรุป Checklist

| ทำอะไร | Files ที่ต้องแก้ |
|--------|-----------------|
| **เพิ่ม Produce Topic** | YAML (ทุก env) → `topics.ts` → Producer method |
| **เพิ่ม Consume Topic** | YAML (ทุก env) → `topics.ts` → Consumer Controller |
| **เพิ่ม ESB API** | YAML (ทุก env) → `api-paths.ts` → ESB Service method |

---

## Creating a New Service

### 1. Clone template

```bash
git clone https://gitlab.entro-lab.com/rationalization/rationalization-template-service.git my-new-service
cd my-new-service && rm -rf .git && git init
```

### 2. Setup

```bash
cp .npmrc.example .npmrc     # แก้ <GITLAB_TOKEN>
cp .env.example .env         # แก้ DATABASE_URL, etc.
npm install
```

### 3. Update config

```yaml
# assets/config/local.config.yaml
app:
  name: "my-new-service"
  component-name: "resource.my-new-service"
  auth-token: "local-dev-token"
```

### 4. สร้าง Module ใหม่

```
src/modules/product/
├── controllers/product.controller.ts
├── managers/product.manager.ts
├── services/product.service.ts
├── dtos/create-product.dto.ts
└── product.module.ts
```

### 5. Register ใน AppModule

```typescript
@Module({
  imports: [FrameworkModule, DatabaseModule.forRoot(), ProductModule],
})
export class AppModule {}
```

### ตัวอย่าง Init 3 Services

```bash
# authentication-service
git clone <template-url> rationalization-authentication-service
cd rationalization-authentication-service
# แก้ app.name → "authentication-service"
# เพิ่ม modules: auth, user, token

# portal-service
git clone <template-url> rationalization-portal-service
cd rationalization-portal-service
# แก้ app.name → "portal-service"
# เพิ่ม modules: order, product, subscription

# ws-service
git clone <template-url> rationalization-ws-service
cd rationalization-ws-service
# แก้ app.name → "ws-service"
# เพิ่ม modules: notification, gateway
```

### 6. Run

```bash
npm run start:local
```

> 📖 ดูตัวอย่างเต็ม — [DOMAIN_SERVICE_WALKTHROUGH.md](DOMAIN_SERVICE_WALKTHROUGH.md#สร้าง-service-ใหม่--step-by-step)
