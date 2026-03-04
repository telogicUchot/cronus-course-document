# System Architecture — Rationalization Services

> Enterprise NestJS microservices สำหรับ Aspect Rationalization

---

## 1. System Context

```mermaid
graph LR
    FE["📱 FE<br/>(ODA Flutter)"]

    subgraph BFF["🟢 Rationalization Services"]
        AUTH["🔐 authentication-service<br/>(Auth, JWT, Token)"]
        PORTAL["📦 portal-service<br/>(Business Logic, CRUD)"]
        WS["🔔 ws-service<br/>(WebSocket, Real-time)"]
    end

    subgraph ESB["🔀 ESB"]
        ESB_KAFKA["📨 Kafka<br/>(Event-Driven)"]
        ESB_API["🌐 REST API<br/>(Sync)"]
    end

    subgraph Backend["🏢 Backend Systems"]
        SKY["SKY"]
        CCSM["CCSM"]
        ATN["ATN"]
    end

    FE -->|"REST"| AUTH
    FE -->|"REST"| PORTAL
    FE -->|"WebSocket"| WS
    PORTAL -->|"Async Events"| ESB_KAFKA
    ESB_KAFKA -->|"Consume"| PORTAL
    PORTAL -->|"Sync HTTP"| ESB_API
    ESB_KAFKA --> Backend
    ESB_API --> Backend
    PORTAL -->|"Notify"| WS

    style BFF fill:#E8F5E9,stroke:#4CAF50,stroke-width:2px
    style AUTH fill:#7B1FA2,color:#fff
    style PORTAL fill:#4CAF50,color:#fff
    style WS fill:#FF9800,color:#fff
    style ESB fill:#FFF3E0,stroke:#E65100,stroke-width:2px,stroke-dasharray:5 5
    style ESB_KAFKA fill:#231F20,color:#fff
    style ESB_API fill:#1565C0,color:#fff
```

### Domain Services

| Service | หน้าที่ | Infra |
|---------|---------|-------|
| **authentication-service** | Auth, JWT validation, login/logout, token refresh | MongoDB, Redis |
| **portal-service** | Business logic, orders, ESB integration, CRUD | MongoDB, Kafka, Redis |
| **ws-service** | WebSocket real-time push, notification broadcast | Redis (pub/sub) |

### ESB 2 รูปแบบ

| | **📨 Kafka (Event-Driven)** | **🌐 REST API (Sync)** |
|---|---|---|
| **เมื่อไหร่ใช้** | Command (เขียน/สั่งงาน) | Query (อ่าน real-time) |
| **ตัวอย่าง** | โอนเงิน, สมัครบริการ | ดึงยอดเงิน, ตรวจสอบสถานะ |
| **Response** | Async → Kafka event กลับ → WebSocket push | Sync → ได้ response ทันที |
| **Base Class** | `BaseKafkaProducer` | `BaseExternalService` |

---

## 2. Request Flows

### Flow A: Kafka Event (Async — Command)

```mermaid
sequenceDiagram
    autonumber
    participant FE as 📱 FE
    participant BFF as 🟢 BFF
    participant Mongo as 🗄️ MongoDB
    participant Kafka as 📨 Kafka
    participant ESB as 🔀 ESB

    FE->>BFF: POST /api/transfer
    BFF->>Mongo: Save pending transaction
    BFF-->>FE: 202 Accepted + txnId
    BFF->>Kafka: Produce event (BaseKafkaProducer)

    Kafka->>ESB: Route event
    ESB-->>Kafka: Result event
    Kafka->>BFF: Consume response
    BFF->>Mongo: Update status
    BFF-->>FE: 🔔 WebSocket push
```

### Flow B: REST API (Sync — Query)

```mermaid
sequenceDiagram
    autonumber
    participant FE as 📱 FE
    participant BFF as 🟢 BFF
    participant Redis as ⚡ Redis
    participant ESB as 🔀 ESB API

    FE->>BFF: GET /api/balance/123
    BFF->>Redis: Cache hit?
    alt Cache hit
        Redis-->>BFF: cached data
    else Cache miss
        BFF->>ESB: GET /esb/balance/123 (BaseExternalService)
        ESB-->>BFF: data
        BFF->>Redis: Set cache (TTL 5 min)
    end
    BFF-->>FE: 200 OK + data
```

---

## 3. Layered Architecture

```
Controller (Kafka / REST / WebSocket)
    ↓
  Manager (orchestration, INBOUND/OUTBOUND log, try/catch, flush)
    ↓
  Service (business logic)
    ↓
Repository           External Service        Producer
 extends              extends                 extends
 BaseMongoRepository  BaseExternalService     BaseKafkaProducer
 (DB log built-in)    (HTTP log built-in)     (Kafka log built-in)
```

| Layer | Purpose | Key Classes |
|-------|---------|-------------|
| **Presentation** | รับ request/event | REST/Kafka Controllers, WebSocket Gateway |
| **Orchestration** | try/catch, flush log | Managers |
| **Business Logic** | Business rules | Services |
| **Data Access** | Abstract outbound (auto log) | `BaseMongoRepository`, `BaseExternalService`, `BaseKafkaProducer` |

### BFF ควรทำอะไร vs ไม่ควรทำอะไร

| ✅ BFF ทำ | ❌ BFF ไม่ทำ (ให้ ESB/Backend) |
|-----------|-------------------------------|
| Auth & JWT validation | Core business logic (คำนวณเงิน) |
| Input validation & sanitize | Direct access ไป core database |
| Data aggregation | Complex batch processing |
| Caching (ลด load ไป backend) | Data migration / ETL |
| Real-time push (WebSocket) | Master data management |
| Event orchestration (Kafka) | Transaction settlement |

---

## 4. Shared Libraries

### `@rationalization/common-lib`

| Export | Description |
|--------|-------------|
| `BaseKafkaProducer` | `publish()` + retry + PRODUCING/PRODUCED log |
| `BaseExternalService` | `callApi()` + error classify + HTTP_REQUEST/HTTP_RESPONSE log |
| `BaseMongoRepository<T>` | CRUD 5 methods + `withLogging()` + DB_REQUEST/DB_RESPONSE log |
| `DatabaseModule` | MongoDB connection with retry |
| `FrameworkModule` | Config + Logger + Context setup |
| `AllExceptionsFilter` | Global error handler |
| `ResultCodes` | Standard response codes |

### ESB Integration (local modules)

> ไม่ใช้ shared lib — แต่ละ service สร้าง ESB calls เองใน `src/external-services/` และ `src/producers/`

| Module | Description |
|--------|-------------|
| `ExternalServicesModule` | ESB HTTP clients (EsbAtnService, EsbSkyService, EsbCcsmService) + startup config validation |
| `ProducersModule` | ESB Kafka producers (EsbAtnProducer, EsbSkyProducer, EsbCcsmProducer) + startup topic validation |
| `ESB_API` | Config path registry (`src/external-services/constants/api-paths.ts`) |
| `TopicConsume` / `TopicProduce` | Kafka topic names loaded from YAML at startup (`src/shared/constants/topics.ts`) |

---

## 5. Error Handling

```mermaid
graph TB
    A["Error Occurs"] --> B{"Which Layer?"}

    B -->|Repository| F["DB Error → Log & Throw"]
    B -->|External Service| G["Classify: Connection / Timeout / System"]
    B -->|Manager| D["try/catch → summaryFlush.flushError()"]

    F --> D
    G --> D
    D --> H["AllExceptionsFilter"]

    H --> I{"Error Type?"}
    I -->|"Business Error"| J["400"]
    I -->|"Not Found"| K["404"]
    I -->|"System Error"| L["500"]

    style H fill:#FF5722,color:#fff
    style G fill:#FF9800,color:#fff
```

---

## 6. Configuration

```mermaid
graph LR
    ENV["ZONE=local|dev|sit|prod"] --> FM["FrameworkModule"]
    YAML["assets/config/{zone}.config.yaml"] --> FM
    FM --> CS["ConfigService (global)"]
    CS --> Svc["Any Service"]

    style FM fill:#2196F3,color:#fff
```

```typescript
const apiUrl = this.configService.get<string>('externalApis.example.url');
const topic = this.configService.get<string>('kafka.topics.example');
```

---

## 7. Infrastructure

| Service | Port | Image | Purpose |
|---------|------|-------|---------|
| **MongoDB** | 27017 | `mongo:7.0` | Document database |
| **Kafka** | 9092 | `confluentinc/cp-kafka:7.6.0` | Message broker (KRaft) |
| **Kafka UI** | 9333 | `provectuslabs/kafka-ui` | Management UI |
| **Redis** | 6379 | `redis:7-alpine` | Caching & pub/sub |

---

**Last Updated**: February 27, 2026
