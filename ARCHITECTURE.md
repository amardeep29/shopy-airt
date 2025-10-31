# Shopify-Airtable Integration: System Architecture

## Table of Contents

1. [High-Level System Architecture](#1-high-level-system-architecture)
2. [Data Flow Diagrams](#2-data-flow-diagrams)
3. [Authentication Flows](#3-authentication-flows)
4. [Multi-Tenant Architecture](#4-multi-tenant-architecture)
5. [Webhook Processing Flow](#5-webhook-processing-flow)
6. [Error Handling & Retry Patterns](#6-error-handling--retry-patterns)
7. [Deployment Architecture](#7-deployment-architecture)
8. [Security Architecture](#8-security-architecture)

---

## 1. High-Level System Architecture

### 1.1 Component Overview

```mermaid
graph TB
    subgraph "Shopify Store Owner"
        SO[Store Owner Browser]
    end

    subgraph "Shopify Platform"
        SA[Shopify Admin]
        SAPI[Shopify Admin API<br/>GraphQL]
        SWH[Shopify Webhooks]
    end

    subgraph "Airtable Platform"
        AT[Airtable Base]
        AAPI[Airtable REST API]
        AWH[Airtable Webhooks]
    end

    subgraph "Your Application"
        subgraph "Frontend"
            UI[Embedded UI<br/>React + Polaris]
            AB[App Bridge]
        end

        subgraph "Backend"
            API[API Server<br/>Node.js/Express]
            AUTH[Auth Service]
            SYNC[Sync Engine]
            WHR[Webhook Receiver]
        end

        subgraph "Data Layer"
            DB[(PostgreSQL<br/>Shops, Credentials,<br/>Sync State)]
            REDIS[(Redis<br/>Queue + Cache)]
        end

        subgraph "Worker Layer"
            WK1[Article Sync Worker]
            WK2[Reconciliation Worker]
            WK3[Polling Worker]
        end

        subgraph "Infrastructure"
            MON[Monitoring<br/>Sentry/Datadog]
            KMS[Encryption<br/>AWS KMS]
        end
    end

    SO -->|1. Install App| SA
    SA -->|2. OAuth| AUTH
    SO -->|3. Access Embedded UI| UI
    UI <-->|App Bridge| AB
    AB <-->|Session Token| API

    UI -->|4. Connect Airtable| API
    API -->|OAuth| AAPI
    API -->|Store Credentials| KMS
    KMS -->|Encrypted| DB

    AT -->|5. Record Changed| AWH
    AWH -->|Webhook| WHR
    WHR -->|Queue Job| REDIS

    REDIS -->|Process| WK1
    WK1 -->|Fetch Records| AAPI
    WK1 -->|Create Article| SAPI
    WK1 -->|Update Status| AAPI
    WK1 -->|Log State| DB

    WK2 -->|Daily Reconciliation| DB
    WK3 -->|Polling Backup| AAPI

    API -->|Errors| MON
    WK1 -->|Errors| MON

    SWH -->|App Uninstalled| WHR
```

### 1.2 Technology Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Frontend** | React 18+ | UI components |
| | Shopify Polaris | Design system |
| | Shopify App Bridge | Embedded app integration |
| **Backend** | Node.js 20+ / Express | API server |
| | @shopify/shopify-api | Shopify SDK |
| | Airtable.js | Airtable SDK |
| **Queue** | Redis | Job queue and caching |
| | Bull | Job processing |
| **Database** | PostgreSQL 15+ | Primary data store |
| | TypeORM / Sequelize | ORM |
| **Infrastructure** | Docker | Containerization |
| | GitHub Actions | CI/CD |
| | AWS / Heroku | Hosting |
| **Monitoring** | Sentry | Error tracking |
| | Datadog | Metrics & logs |
| **Security** | AWS KMS | Credential encryption |
| | Helmet.js | Security headers |

---

## 2. Data Flow Diagrams

### 2.1 Article Creation Flow (Happy Path)

```mermaid
sequenceDiagram
    participant User as Store Owner
    participant AT as Airtable
    participant AWH as Airtable Webhook
    participant API as Backend API
    participant Q as Redis Queue
    participant W as Worker
    participant S as Shopify API
    participant DB as Database

    User->>AT: 1. Create article record<br/>Status = "Generate"
    AT->>AWH: 2. Trigger webhook
    AWH->>API: 3. POST /webhook/airtable

    Note over API: Validate & authenticate

    API->>DB: 4. Check for duplicates
    DB-->>API: No duplicates

    API->>Q: 5. Enqueue job
    API-->>AWH: 6. 200 OK (< 1 sec)

    Q->>W: 7. Dequeue job

    Note over W: Rate limit check

    W->>DB: 8. Get shop credentials
    DB-->>W: Decrypted tokens

    W->>AT: 9. Fetch full record
    AT-->>W: Article data

    Note over W: Transform data

    W->>S: 10. articleCreate mutation
    S-->>W: Article created

    W->>AT: 11. Update status to "Published"
    AT-->>W: Updated

    W->>DB: 12. Log sync state
    DB-->>W: Saved

    W-->>Q: 13. Job complete

    Note over User: Article now live in Shopify
```

### 2.2 Webhook Processing with Error Handling

```mermaid
sequenceDiagram
    participant AWH as Airtable Webhook
    participant API as Backend API
    participant Redis as Redis
    participant Q as Queue
    participant W as Worker
    participant S as Shopify API
    participant MON as Monitoring

    AWH->>API: Webhook event

    Note over API: Check idempotency

    API->>Redis: Check if processed
    Redis-->>API: Not found

    API->>Q: Enqueue job
    API->>Redis: Mark as received (24h TTL)
    API-->>AWH: 200 OK

    Q->>W: Process job (Attempt 1)

    W->>S: Create article
    S-->>W: 429 Rate Limit Error

    Note over W: Exponential backoff

    W-->>Q: Retry after 2s

    Q->>W: Process job (Attempt 2)
    W->>S: Create article
    S-->>W: 401 Auth Error

    W->>MON: Alert: Auth failure
    W->>Q: Mark as failed (no retry)

    MON->>API: Notify admin

    Note over API: Shop needs reauth
```

### 2.3 Polling Backup Sync Flow

```mermaid
graph TB
    START[Cron Trigger<br/>Every 15 min]

    START --> FETCH[Fetch all active shops]

    FETCH --> LOOP{For each shop}

    LOOP -->|Next shop| LAST[Get last sync time]

    LAST --> QUERY[Query Airtable:<br/>Status='Generate'<br/>Modified > last_sync]

    QUERY --> CHECK{Records found?}

    CHECK -->|No| LOOP
    CHECK -->|Yes| DEDUP[Check against<br/>sync_logs]

    DEDUP --> FILTER[Filter out<br/>already processed]

    FILTER --> QUEUE[Enqueue sync jobs]

    QUEUE --> UPDATE[Update last_sync_time]

    UPDATE --> LOOP

    LOOP -->|Done| END[Complete]

    style START fill:#e1f5ff
    style END fill:#c8e6c9
    style QUEUE fill:#fff9c4
```

### 2.4 Reconciliation Flow (Daily)

```mermaid
graph TB
    START[Daily Cron<br/>2:00 AM UTC]

    START --> SHOPS[Fetch all shops]

    SHOPS --> LOOP{For each shop}

    LOOP -->|Next| FETCH_AT[Fetch Airtable records<br/>Status='Published']

    FETCH_AT --> FETCH_SH[Fetch Shopify articles<br/>from blog]

    FETCH_SH --> COMPARE[Compare article IDs]

    COMPARE --> MISS{Missing articles?}

    MISS -->|Yes| LOG[Log discrepancy]
    LOG --> QUEUE[Queue resync jobs]
    QUEUE --> NOTIFY[Notify monitoring]

    MISS -->|No| STATUS{Status mismatch?}

    STATUS -->|Yes| UPDATE[Queue status update]
    UPDATE --> LOOP

    STATUS -->|No| LOOP

    NOTIFY --> LOOP

    LOOP -->|Done| REPORT[Generate report]

    REPORT --> END[Complete]

    style START fill:#e1f5ff
    style END fill:#c8e6c9
    style MISS fill:#ffcdd2
    style QUEUE fill:#fff9c4
```

---

## 3. Authentication Flows

### 3.1 Shopify OAuth Flow

```mermaid
sequenceDiagram
    participant User as Store Owner
    participant Shop as Shopify Admin
    participant App as Backend App
    participant DB as Database

    User->>Shop: 1. Click "Install App"
    Shop->>App: 2. GET /auth?shop=store.myshopify.com

    Note over App: Generate nonce<br/>Store in session

    App-->>Shop: 3. Redirect to OAuth URL
    Shop->>User: 4. Show permission screen
    User->>Shop: 5. Click "Install"

    Shop->>App: 6. GET /callback?code=xxx&shop=...

    Note over App: Verify nonce<br/>Validate HMAC

    App->>Shop: 7. POST /oauth/access_token
    Shop-->>App: 8. access_token + scopes

    App->>DB: 9. Encrypt & store token
    DB-->>App: Shop record created

    App->>Shop: 10. Register webhooks

    App-->>User: 11. Redirect to app UI

    Note over User: App installed successfully
```

### 3.2 Airtable OAuth Flow

```mermaid
sequenceDiagram
    participant User as Store Owner
    participant UI as App UI
    participant Backend as Backend API
    participant AT as Airtable OAuth
    participant ATAPI as Airtable API
    participant DB as Database

    User->>UI: 1. Click "Connect Airtable"
    UI->>Backend: 2. GET /api/airtable/oauth/start

    Note over Backend: Generate state parameter

    Backend->>DB: 3. Store state temporarily
    Backend-->>UI: 4. OAuth URL

    UI-->>AT: 5. Redirect to Airtable
    AT->>User: 6. Show permission screen
    User->>AT: 7. Grant access to bases

    AT-->>Backend: 8. GET /callback?code=xxx&state=...

    Note over Backend: Verify state

    Backend->>AT: 9. POST /oauth2/v1/token<br/>(exchange code)
    AT-->>Backend: 10. access_token + refresh_token

    Backend->>ATAPI: 11. GET /v0/meta/bases<br/>(test token)
    ATAPI-->>Backend: 12. User's bases

    Backend->>DB: 13. Encrypt & store tokens
    DB-->>Backend: Credentials saved

    Backend-->>UI: 14. Redirect to config page
    UI->>User: 15. Show base selection

    Note over User: Airtable connected
```

### 3.3 Session Token Verification (Per Request)

```mermaid
graph TB
    START[Frontend Request]

    START --> BRIDGE[App Bridge generates<br/>session token JWT]

    BRIDGE --> REQ[Add to Authorization header]

    REQ --> API[Backend receives request]

    API --> VERIFY{Valid session token?}

    VERIFY -->|No| ERROR[401 Unauthorized]
    ERROR --> END1[Return error]

    VERIFY -->|Yes| DECODE[Decode JWT]

    DECODE --> SHOP[Extract shop domain]

    SHOP --> DB[Fetch shop from database]

    DB --> FOUND{Shop exists?}

    FOUND -->|No| ERROR2[404 Shop not found]
    ERROR2 --> END2[Return error]

    FOUND -->|Yes| DECRYPT[Decrypt access token]

    DECRYPT --> ATTACH[Attach to request context]

    ATTACH --> PROCESS[Process request]

    PROCESS --> END3[Return response]

    style START fill:#e1f5ff
    style END1 fill:#ffcdd2
    style END2 fill:#ffcdd2
    style END3 fill:#c8e6c9
```

---

## 4. Multi-Tenant Architecture

### 4.1 Tenant Isolation Pattern

```mermaid
graph TB
    subgraph "Request Flow"
        REQ[HTTP Request]

        REQ --> MW1[Session Token Middleware]
        MW1 --> MW2[Shop Resolver Middleware]
        MW2 --> MW3[Tenant Context Middleware]
        MW3 --> CTRL[Controller]
    end

    subgraph "Tenant Context"
        CTX[Request Context]
        CTX --> SHOP_ID[shop_id: 123]
        CTX --> TOKENS[Decrypted Tokens]
        CTX --> SCOPES[Access Scopes]
    end

    subgraph "Data Access Layer"
        CTRL --> DAL[Data Access Layer]

        DAL --> QUERY{Query Type}

        QUERY -->|Read| SELECT[SELECT * FROM table<br/>WHERE shop_id = 123]
        QUERY -->|Write| INSERT[INSERT INTO table<br/>VALUES shop_id = 123]
        QUERY -->|Update| UPDATE[UPDATE table SET ...<br/>WHERE shop_id = 123]
        QUERY -->|Delete| DELETE[DELETE FROM table<br/>WHERE shop_id = 123]
    end

    subgraph "Database"
        SELECT --> DB[(PostgreSQL)]
        INSERT --> DB
        UPDATE --> DB
        DELETE --> DB
    end

    style MW3 fill:#fff9c4
    style CTX fill:#fff9c4
    style DAL fill:#c8e6c9
```

### 4.2 Data Partitioning Strategy

```mermaid
graph LR
    subgraph "Application Layer"
        APP[Application Servers]
    end

    subgraph "Connection Pool"
        POOL[PgBouncer<br/>Connection Pooling]
    end

    subgraph "Database Cluster"
        PRIMARY[(Primary<br/>Write)]

        REPLICA1[(Read Replica 1)]
        REPLICA2[(Read Replica 2)]
    end

    subgraph "Tables (All Tenant-Scoped)"
        T1[shops<br/>PK: id]
        T2[api_credentials<br/>FK: shop_id]
        T3[sync_logs<br/>FK: shop_id]
        T4[webhook_events<br/>FK: shop_id]
    end

    APP --> POOL

    POOL -->|Writes| PRIMARY
    POOL -->|Reads| REPLICA1
    POOL -->|Reads| REPLICA2

    PRIMARY -.->|Replication| REPLICA1
    PRIMARY -.->|Replication| REPLICA2

    PRIMARY --> T1
    PRIMARY --> T2
    PRIMARY --> T3
    PRIMARY --> T4

    style T1 fill:#e1f5ff
    style T2 fill:#e1f5ff
    style T3 fill:#e1f5ff
    style T4 fill:#e1f5ff
```

### 4.3 Per-Tenant Queue Isolation

```mermaid
graph TB
    subgraph "Job Submission"
        API[API Server]
    end

    subgraph "Redis Queue Structure"
        Q1[Queue: shop-123<br/>Limiter: 2 req/sec]
        Q2[Queue: shop-456<br/>Limiter: 2 req/sec]
        Q3[Queue: shop-789<br/>Limiter: 2 req/sec]
        QN[Queue: shop-N<br/>Limiter: 2 req/sec]
    end

    subgraph "Worker Pool"
        W1[Worker 1]
        W2[Worker 2]
        W3[Worker 3]
        WN[Worker N]
    end

    API -->|Enqueue for Shop 123| Q1
    API -->|Enqueue for Shop 456| Q2
    API -->|Enqueue for Shop 789| Q3
    API -->|Enqueue for Shop N| QN

    Q1 -.->|Process| W1
    Q2 -.->|Process| W2
    Q3 -.->|Process| W3
    QN -.->|Process| WN

    W1 -.->|Can also process| Q2
    W2 -.->|Can also process| Q3
    W3 -.->|Can also process| QN

    style Q1 fill:#fff9c4
    style Q2 fill:#fff9c4
    style Q3 fill:#fff9c4
    style QN fill:#fff9c4
```

---

## 5. Webhook Processing Flow

### 5.1 Webhook Handler Architecture

```mermaid
graph TB
    START[Webhook Request]

    START --> VALIDATE{Valid request?}

    VALIDATE -->|No| REJECT[400 Bad Request]
    REJECT --> END1[End]

    VALIDATE -->|Yes| DEDUP{Already processed?}

    DEDUP -->|Yes| OK[200 OK - Duplicate]
    OK --> END2[End]

    DEDUP -->|No| PARSE[Parse payload]

    PARSE --> ENRICH[Enrich with metadata]

    ENRICH --> QUEUE[Add to queue]

    QUEUE --> REDIS[Store event ID<br/>TTL: 24h]

    REDIS --> RESPOND[200 OK]

    RESPOND --> END3[End]

    QUEUE -.->|Async| WORKER[Worker processes job]

    style START fill:#e1f5ff
    style END1 fill:#ffcdd2
    style END2 fill:#fff9c4
    style END3 fill:#c8e6c9
    style WORKER fill:#c8e6c9
```

### 5.2 Webhook Reliability Pattern

```mermaid
graph TB
    subgraph "Primary Path: Webhooks"
        AT1[Airtable Change]
        AT1 --> WH1[Webhook Fired]
        WH1 --> API1[API receives]
        API1 --> Q1[Queue Job]
        Q1 --> P1[Process within 5s]
    end

    subgraph "Backup Path: Polling"
        CRON[Cron: Every 15 min]
        CRON --> POLL[Poll Airtable]
        POLL --> COMP[Compare with sync_logs]
        COMP --> MISS{Missing records?}
        MISS -->|Yes| Q2[Queue Jobs]
        MISS -->|No| SKIP[Skip]
    end

    subgraph "Reconciliation Path"
        DAILY[Daily: 2 AM]
        DAILY --> FULL[Full comparison]
        FULL --> FIX[Fix inconsistencies]
        FIX --> REPORT[Generate report]
    end

    subgraph "Monitoring"
        P1 --> LOG1[Log success]
        Q2 --> LOG2[Log recovered]
        FIX --> LOG3[Log fixed]

        LOG1 --> METRICS[Metrics Dashboard]
        LOG2 --> METRICS
        LOG3 --> METRICS

        METRICS --> ALERT{Issues detected?}
        ALERT -->|Yes| NOTIFY[Alert team]
    end

    style P1 fill:#c8e6c9
    style Q2 fill:#fff9c4
    style FIX fill:#ffb74d
    style NOTIFY fill:#ffcdd2
```

### 5.3 Idempotency Pattern

```mermaid
graph TB
    START[Job dequeued]

    START --> INPUT[Extract:<br/>- airtable_record_id<br/>- event_id<br/>- timestamp]

    INPUT --> CHECK1{Check sync_logs}

    CHECK1 -->|Exists with<br/>same event_id| DONE1[Skip - already processed]
    DONE1 --> END1[Complete]

    CHECK1 -->|Exists with<br/>newer timestamp| DONE2[Skip - newer version exists]
    DONE2 --> END2[Complete]

    CHECK1 -->|Not exists or<br/>older timestamp| PROCEED[Proceed with sync]

    PROCEED --> FETCH[Fetch from Airtable]

    FETCH --> CREATE[Create in Shopify]

    CREATE --> SUCCESS{Success?}

    SUCCESS -->|No| RETRY[Throw error<br/>for retry]
    RETRY --> END3[Retry later]

    SUCCESS -->|Yes| RECORD[Record in sync_logs:<br/>- record_id<br/>- event_id<br/>- timestamp<br/>- shopify_article_id]

    RECORD --> UPDATE[Update Airtable status]

    UPDATE --> END4[Complete]

    style DONE1 fill:#fff9c4
    style DONE2 fill:#fff9c4
    style END4 fill:#c8e6c9
    style RETRY fill:#ffcdd2
```

---

## 6. Error Handling & Retry Patterns

### 6.1 Error Classification

```mermaid
graph TB
    ERROR[Error Occurred]

    ERROR --> CLASSIFY{Error Type}

    CLASSIFY -->|Rate Limit<br/>429| RATE[Exponential Backoff]
    RATE --> RETRY1[Retry after delay:<br/>2s, 4s, 8s, 16s, 32s]
    RETRY1 --> REQUEUE1[Requeue job]

    CLASSIFY -->|Auth Error<br/>401/403| AUTH[Authentication Failed]
    AUTH --> NOTIFY1[Notify shop owner]
    NOTIFY1 --> FAIL1[Mark job as failed<br/>Do NOT retry]

    CLASSIFY -->|Transient Error<br/>500/503/Timeout| TRANSIENT[Temporary Issue]
    TRANSIENT --> RETRY2[Retry with backoff:<br/>Max 5 attempts]
    RETRY2 --> REQUEUE2[Requeue job]

    CLASSIFY -->|Validation Error<br/>400/422| VALIDATION[Invalid Data]
    VALIDATION --> LOG[Log error details]
    LOG --> NOTIFY2[Notify monitoring]
    NOTIFY2 --> FAIL2[Mark as failed<br/>Do NOT retry]

    CLASSIFY -->|Not Found<br/>404| NOTFOUND[Resource Missing]
    NOTFOUND --> CHECK{Critical resource?}
    CHECK -->|Yes - Blog| CREATE[Try to create]
    CREATE --> REQUEUE3[Requeue job]
    CHECK -->|No - Article| FAIL3[Mark as failed]

    CLASSIFY -->|Unknown| UNKNOWN[Unexpected Error]
    UNKNOWN --> ALERT[Alert team immediately]
    ALERT --> RETRY3[Retry cautiously]

    style FAIL1 fill:#ffcdd2
    style FAIL2 fill:#ffcdd2
    style FAIL3 fill:#ffcdd2
    style ALERT fill:#ff5252
    style REQUEUE1 fill:#fff9c4
    style REQUEUE2 fill:#fff9c4
    style REQUEUE3 fill:#fff9c4
```

### 6.2 Retry Strategy with Circuit Breaker

```mermaid
stateDiagram-v2
    [*] --> Closed: Initial State

    Closed --> Open: Failure threshold reached<br/>(e.g., 5 failures in 1 min)

    Open --> HalfOpen: After timeout<br/>(e.g., 30 seconds)

    HalfOpen --> Closed: Test request succeeds
    HalfOpen --> Open: Test request fails

    Closed --> Closed: Request succeeds
    Closed --> Closed: Request fails<br/>(count < threshold)

    note right of Open
        All requests fail immediately
        Return cached data or fallback
    end note

    note right of HalfOpen
        Allow single test request
        Determine if service recovered
    end note

    note right of Closed
        Normal operation
        Track failure rate
    end note
```

### 6.3 Dead Letter Queue Pattern

```mermaid
graph TB
    START[Job Attempt 1]

    START --> TRY1{Success?}

    TRY1 -->|No| WAIT1[Wait 2s]
    WAIT1 --> TRY2[Job Attempt 2]

    TRY2 --> CHECK2{Success?}

    CHECK2 -->|No| WAIT2[Wait 4s]
    WAIT2 --> TRY3[Job Attempt 3]

    TRY3 --> CHECK3{Success?}

    CHECK3 -->|No| WAIT3[Wait 8s]
    WAIT3 --> TRY4[Job Attempt 4]

    TRY4 --> CHECK4{Success?}

    CHECK4 -->|No| WAIT4[Wait 16s]
    WAIT4 --> TRY5[Job Attempt 5]

    TRY5 --> CHECK5{Success?}

    CHECK5 -->|No| DLQ[Move to Dead Letter Queue]

    TRY1 -->|Yes| SUCCESS[Complete]
    CHECK2 -->|Yes| SUCCESS
    CHECK3 -->|Yes| SUCCESS
    CHECK4 -->|Yes| SUCCESS
    CHECK5 -->|Yes| SUCCESS

    DLQ --> ALERT[Alert Operations Team]
    ALERT --> MANUAL[Manual Investigation Required]

    MANUAL --> RESOLVE{Resolvable?}

    RESOLVE -->|Yes| FIX[Fix issue]
    FIX --> RETRY[Manually retry job]
    RETRY --> SUCCESS

    RESOLVE -->|No| DISCARD[Discard job]
    DISCARD --> NOTIFY_USER[Notify shop owner]

    style DLQ fill:#ffcdd2
    style ALERT fill:#ff5252
    style SUCCESS fill:#c8e6c9
    style DISCARD fill:#9e9e9e
```

---

## 7. Deployment Architecture

### 7.1 Infrastructure Overview

```mermaid
graph TB
    subgraph "DNS & CDN"
        DNS[Route 53 / Cloudflare DNS]
        CDN[CloudFront CDN]
    end

    subgraph "Load Balancing"
        ALB[Application Load Balancer]
    end

    subgraph "Application Tier - Auto Scaling Group"
        APP1[App Server 1<br/>API + Frontend]
        APP2[App Server 2<br/>API + Frontend]
        APP3[App Server N<br/>API + Frontend]
    end

    subgraph "Worker Tier - Auto Scaling Group"
        W1[Worker 1<br/>Job Processor]
        W2[Worker 2<br/>Job Processor]
        W3[Worker N<br/>Job Processor]
    end

    subgraph "Data Tier"
        RDS[(RDS PostgreSQL<br/>Multi-AZ)]
        REDIS[(ElastiCache Redis<br/>Cluster Mode)]
    end

    subgraph "Storage"
        S3[S3 Bucket<br/>Logs & Backups]
    end

    subgraph "Security & Monitoring"
        KMS[AWS KMS<br/>Encryption Keys]
        CW[CloudWatch<br/>Metrics & Logs]
        SENTRY[Sentry<br/>Error Tracking]
    end

    DNS --> CDN
    CDN --> ALB

    ALB --> APP1
    ALB --> APP2
    ALB --> APP3

    APP1 --> RDS
    APP2 --> RDS
    APP3 --> RDS

    APP1 --> REDIS
    APP2 --> REDIS
    APP3 --> REDIS

    REDIS --> W1
    REDIS --> W2
    REDIS --> W3

    W1 --> RDS
    W2 --> RDS
    W3 --> RDS

    APP1 --> KMS
    W1 --> KMS

    APP1 --> S3
    RDS --> S3

    APP1 --> CW
    APP1 --> SENTRY
    W1 --> CW
    W1 --> SENTRY

    style RDS fill:#e1f5ff
    style REDIS fill:#fff9c4
    style KMS fill:#ffcdd2
```

### 7.2 Scaling Strategy

```mermaid
graph TB
    subgraph "Horizontal Scaling Triggers"
        CPU[CPU > 70%<br/>for 5 minutes]
        MEM[Memory > 80%<br/>for 5 minutes]
        QUEUE[Queue depth > 1000<br/>jobs]
        LATENCY[P95 latency > 2s]
    end

    subgraph "Auto Scaling Actions"
        CPU --> SCALE_APP[Scale App Servers<br/>Min: 2, Max: 10]
        MEM --> SCALE_APP
        LATENCY --> SCALE_APP

        QUEUE --> SCALE_WORKER[Scale Workers<br/>Min: 2, Max: 20]
    end

    subgraph "Vertical Scaling (Manual)"
        DB_LOAD[DB CPU > 80%<br/>consistently]
        DB_CONN[Connection pool<br/>exhausted]

        DB_LOAD --> UPGRADE_DB[Upgrade RDS instance]
        DB_CONN --> UPGRADE_DB

        REDIS_MEM[Redis memory > 80%]
        REDIS_MEM --> UPGRADE_REDIS[Upgrade Redis cluster]
    end

    subgraph "Monitoring"
        SCALE_APP --> METRICS[CloudWatch Metrics]
        SCALE_WORKER --> METRICS
        UPGRADE_DB --> METRICS
        UPGRADE_REDIS --> METRICS

        METRICS --> DASHBOARD[Grafana Dashboard]
        METRICS --> ALERTS[PagerDuty Alerts]
    end

    style SCALE_APP fill:#c8e6c9
    style SCALE_WORKER fill:#c8e6c9
    style UPGRADE_DB fill:#fff9c4
    style UPGRADE_REDIS fill:#fff9c4
```

### 7.3 Deployment Pipeline

```mermaid
graph LR
    START[Git Push]

    START --> TRIGGER[GitHub Actions<br/>Triggered]

    TRIGGER --> TEST[Run Tests]

    TEST --> PASSED{Tests Pass?}

    PASSED -->|No| FAIL[Notify Team]
    FAIL --> END1[Stop]

    PASSED -->|Yes| LINT[Lint & Security Scan]

    LINT --> BUILD[Build Docker Image]

    BUILD --> TAG[Tag Image]

    TAG --> PUSH[Push to ECR/Registry]

    PUSH --> DEPLOY_STAGING[Deploy to Staging]

    DEPLOY_STAGING --> SMOKE[Smoke Tests]

    SMOKE --> APPROVE{Manual Approval}

    APPROVE -->|No| END2[Stop]

    APPROVE -->|Yes| DEPLOY_PROD[Deploy to Production<br/>Blue-Green]

    DEPLOY_PROD --> HEALTH[Health Checks]

    HEALTH --> MONITOR[Monitor for 30 min]

    MONITOR --> STABLE{Stable?}

    STABLE -->|No| ROLLBACK[Automatic Rollback]
    ROLLBACK --> ALERT[Alert Team]
    ALERT --> END3[Stop]

    STABLE -->|Yes| SWITCH[Switch Traffic<br/>to New Version]

    SWITCH --> COMPLETE[Deployment Complete]

    COMPLETE --> END4[Success]

    style FAIL fill:#ffcdd2
    style ROLLBACK fill:#ffcdd2
    style COMPLETE fill:#c8e6c9
```

---

## 8. Security Architecture

### 8.1 Security Layers

```mermaid
graph TB
    subgraph "Network Security"
        WAF[WAF<br/>Web Application Firewall]
        DDOS[DDoS Protection<br/>CloudFlare/Shield]
        TLS[TLS 1.3<br/>HTTPS Only]
    end

    subgraph "Application Security"
        HELMET[Security Headers<br/>Helmet.js]
        CSP[Content Security Policy]
        CSRF[CSRF Protection]
        RATE[Rate Limiting<br/>Per IP/Shop]
        INPUT[Input Validation<br/>& Sanitization]
    end

    subgraph "Authentication & Authorization"
        OAUTH[OAuth 2.0]
        SESSION[Session Tokens<br/>JWT]
        SCOPE[Scope Validation]
        TENANT[Tenant Isolation]
    end

    subgraph "Data Security"
        ENCRYPT_TRANSIT[Encryption in Transit<br/>TLS]
        ENCRYPT_REST[Encryption at Rest<br/>AES-256]
        KMS[Key Management<br/>AWS KMS]
        HASH[Password Hashing<br/>bcrypt]
    end

    subgraph "Monitoring & Compliance"
        AUDIT[Audit Logging]
        SIEM[SIEM Integration]
        GDPR[GDPR Compliance]
        VULN[Vulnerability Scanning]
    end

    Internet[Internet Traffic] --> WAF
    WAF --> DDOS
    DDOS --> TLS
    TLS --> HELMET
    HELMET --> CSP
    CSP --> CSRF
    CSRF --> RATE
    RATE --> INPUT

    INPUT --> OAUTH
    OAUTH --> SESSION
    SESSION --> SCOPE
    SCOPE --> TENANT

    TENANT --> ENCRYPT_TRANSIT
    ENCRYPT_TRANSIT --> ENCRYPT_REST
    ENCRYPT_REST --> KMS

    KMS --> AUDIT
    AUDIT --> SIEM

    style WAF fill:#ffcdd2
    style KMS fill:#ffcdd2
    style TENANT fill:#ffcdd2
    style GDPR fill:#c8e6c9
```

### 8.2 Credential Encryption Flow

```mermaid
sequenceDiagram
    participant App as Application
    participant KMS as AWS KMS
    participant DB as Database

    Note over App: Shop completes OAuth

    App->>App: Receive access_token

    App->>KMS: Encrypt(access_token, key_id)
    KMS-->>App: Encrypted ciphertext

    App->>DB: Store ciphertext
    DB-->>App: Saved

    Note over App: Later: Need to use token

    App->>DB: Fetch ciphertext
    DB-->>App: Encrypted token

    App->>KMS: Decrypt(ciphertext, key_id)
    KMS-->>App: Plaintext access_token

    App->>App: Use token for API call

    Note over App: Token never stored in memory longer than needed

    App->>App: Clear token from memory
```

### 8.3 GDPR Data Flow

```mermaid
graph TB
    START[GDPR Webhook Received]

    START --> TYPE{Webhook Type}

    TYPE -->|customers/<br/>data_request| REQUEST[Data Request]
    TYPE -->|customers/<br/>redact| REDACT[Customer Redact]
    TYPE -->|shop/<br/>redact| SHOP_REDACT[Shop Redact]

    REQUEST --> IDENTIFY1[Identify customer data]
    IDENTIFY1 --> COLLECT[Collect all data:<br/>- Orders<br/>- Personal info<br/>- Activity logs]
    COLLECT --> EXPORT[Export as JSON]
    EXPORT --> SEND[Send to shop owner]
    SEND --> LOG1[Log completion]

    REDACT --> IDENTIFY2[Identify customer records]
    IDENTIFY2 --> ANONYMIZE[Anonymize PII:<br/>- Email<br/>- Name<br/>- Phone]
    ANONYMIZE --> LOG2[Log completion]

    SHOP_REDACT --> VERIFY[Verify 48h passed<br/>since uninstall]
    VERIFY --> DELETE[Delete shop data:<br/>- Credentials<br/>- Sync logs<br/>- Webhooks<br/>- All associated data]
    DELETE --> REVOKE[Revoke API tokens]
    REVOKE --> LOG3[Log completion]

    LOG1 --> END[Complete]
    LOG2 --> END
    LOG3 --> END

    style REQUEST fill:#fff9c4
    style REDACT fill:#ffb74d
    style SHOP_REDACT fill:#ffcdd2
    style END fill:#c8e6c9
```

---

## 9. Database Schema Design

### 9.1 Entity Relationship Diagram

```mermaid
erDiagram
    SHOPS ||--o{ API_CREDENTIALS : has
    SHOPS ||--o{ SYNC_LOGS : has
    SHOPS ||--o{ WEBHOOK_EVENTS : receives
    SHOPS ||--o{ JOBS : processes

    SHOPS {
        bigint id PK
        string shopify_domain UK
        string shopify_token
        string access_scopes
        boolean setup_completed
        timestamp installed_at
        timestamp uninstalled_at
        timestamp created_at
        timestamp updated_at
    }

    API_CREDENTIALS {
        bigint id PK
        bigint shop_id FK
        string service_name
        string oauth_token
        string refresh_token
        string api_endpoint
        json authorized_bases
        timestamp token_expires_at
        boolean active
        timestamp created_at
        timestamp updated_at
    }

    SYNC_LOGS {
        bigint id PK
        bigint shop_id FK
        string airtable_base_id
        string airtable_table_id
        string airtable_record_id
        string shopify_blog_id
        string shopify_article_id
        string event_id
        string status
        json article_data
        json error_details
        timestamp synced_at
        timestamp created_at
        timestamp updated_at
    }

    WEBHOOK_EVENTS {
        bigint id PK
        bigint shop_id FK
        string source
        string event_type
        string event_id UK
        json payload
        string status
        integer retry_count
        timestamp processed_at
        timestamp created_at
        timestamp updated_at
    }

    JOBS {
        bigint id PK
        bigint shop_id FK
        string job_type
        string status
        json data
        integer attempts
        json error
        timestamp completed_at
        timestamp created_at
        timestamp updated_at
    }
```

### 9.2 Database Indexes

```sql
-- Shops table
CREATE UNIQUE INDEX idx_shops_domain ON shops(shopify_domain);
CREATE INDEX idx_shops_active ON shops(id) WHERE uninstalled_at IS NULL;

-- API Credentials table
CREATE UNIQUE INDEX idx_api_creds_shop_service ON api_credentials(shop_id, service_name);
CREATE INDEX idx_api_creds_expiry ON api_credentials(token_expires_at) WHERE active = true;

-- Sync Logs table
CREATE INDEX idx_sync_logs_shop ON sync_logs(shop_id, created_at DESC);
CREATE INDEX idx_sync_logs_record ON sync_logs(airtable_record_id, event_id);
CREATE INDEX idx_sync_logs_article ON sync_logs(shopify_article_id);
CREATE INDEX idx_sync_logs_status ON sync_logs(status, created_at) WHERE status = 'failed';

-- Webhook Events table
CREATE UNIQUE INDEX idx_webhook_events_event_id ON webhook_events(event_id);
CREATE INDEX idx_webhook_events_shop ON webhook_events(shop_id, created_at DESC);
CREATE INDEX idx_webhook_events_pending ON webhook_events(status, created_at) WHERE status = 'pending';

-- Jobs table
CREATE INDEX idx_jobs_shop ON jobs(shop_id, created_at DESC);
CREATE INDEX idx_jobs_status ON jobs(status, created_at);
CREATE INDEX idx_jobs_type ON jobs(job_type, status);
```

---

## 10. Performance Optimization Strategy

### 10.1 Caching Strategy

```mermaid
graph TB
    REQUEST[API Request]

    REQUEST --> CHECK_CACHE{Check Redis Cache}

    CHECK_CACHE -->|Hit| RETURN_CACHE[Return cached data]
    RETURN_CACHE --> END1[End - Fast]

    CHECK_CACHE -->|Miss| QUERY_DB[Query Database]

    QUERY_DB --> PROCESS[Process data]

    PROCESS --> CACHE[Store in Redis<br/>TTL based on data type]

    CACHE --> RETURN_DATA[Return data]

    RETURN_DATA --> END2[End]

    subgraph "Cache TTL Strategy"
        SHOP_DATA[Shop Data: 1 hour]
        CREDENTIALS[Credentials: 5 minutes]
        SYNC_STATUS[Sync Status: 30 seconds]
        CONFIG[Configuration: 24 hours]
    end

    style RETURN_CACHE fill:#c8e6c9
    style CACHE fill:#fff9c4
```

### 10.2 Query Optimization

```mermaid
graph TB
    START[Slow Query Detected]

    START --> ANALYZE[EXPLAIN ANALYZE]

    ANALYZE --> CHECK{Optimization Type}

    CHECK -->|Missing Index| INDEX[Add Index]
    INDEX --> TEST1[Test Performance]

    CHECK -->|N+1 Query| EAGER[Use Eager Loading]
    EAGER --> TEST2[Test Performance]

    CHECK -->|Large Dataset| PAGINATE[Implement Pagination]
    PAGINATE --> TEST3[Test Performance]

    CHECK -->|Complex Join| DENORMALIZE[Consider Denormalization]
    DENORMALIZE --> TEST4[Test Performance]

    CHECK -->|Aggregation| MATERIALIZE[Materialized View]
    MATERIALIZE --> TEST5[Test Performance]

    TEST1 --> MEASURE{Improved?}
    TEST2 --> MEASURE
    TEST3 --> MEASURE
    TEST4 --> MEASURE
    TEST5 --> MEASURE

    MEASURE -->|Yes| DEPLOY[Deploy to Production]
    MEASURE -->|No| ANALYZE

    DEPLOY --> MONITOR[Monitor Performance]

    style DEPLOY fill:#c8e6c9
```

---

## Summary

This architecture document provides comprehensive diagrams and patterns for building a robust, scalable Shopify-Airtable integration. Key architectural principles:

1. **Multi-tenant isolation** - Every data access is tenant-scoped
2. **Queue-based processing** - Respects rate limits and ensures reliability
3. **Dual-mode sync** - Webhooks + polling + reconciliation for maximum reliability
4. **Security-first** - Encryption, OAuth, proper authentication flows
5. **Observability** - Comprehensive monitoring and error handling
6. **Scalability** - Horizontal scaling with proper data partitioning

The architecture is designed to handle:
- Hundreds of simultaneous shops
- Thousands of articles per day
- API rate limits on both platforms
- Webhook failures and network issues
- Multi-tenant security requirements
- GDPR compliance

All diagrams use Mermaid syntax and can be rendered in any Markdown viewer that supports Mermaid.

---

**Document Version:** 1.0
**Last Updated:** 2025-10-31
**Owner:** Development Team
