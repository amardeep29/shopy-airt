# Database Schema Design

## Overview

This document defines the complete database schema for the Shopify-Airtable integration application. The schema is designed for PostgreSQL 15+ and follows multi-tenant best practices.

## Design Principles

1. **Tenant Isolation**: Every table includes `shop_id` foreign key for data isolation
2. **Encryption**: Sensitive fields (tokens, credentials) are encrypted at rest
3. **Audit Trail**: All tables include timestamps for tracking
4. **Soft Deletes**: Important tables support soft deletion for data recovery
5. **Indexing**: Strategic indexes for query performance
6. **Constraints**: Enforce data integrity at database level

---

## Schema Diagram

```mermaid
erDiagram
    SHOPS ||--o{ API_CREDENTIALS : has
    SHOPS ||--o{ SYNC_LOGS : has
    SHOPS ||--o{ WEBHOOK_EVENTS : receives
    SHOPS ||--o{ JOBS : processes
    SHOPS ||--o{ SYNC_CONFIGURATIONS : configures
    SHOPS ||--o{ AUDIT_LOGS : logs

    SHOPS {
        bigint id PK
        varchar shopify_domain UK
        text shopify_token
        varchar access_scopes
        boolean setup_completed
        jsonb shop_metadata
        timestamp installed_at
        timestamp uninstalled_at
        timestamp created_at
        timestamp updated_at
    }

    API_CREDENTIALS {
        bigint id PK
        bigint shop_id FK
        varchar service_name
        text oauth_token
        text refresh_token
        varchar api_endpoint
        jsonb authorized_bases
        timestamp token_expires_at
        boolean active
        timestamp created_at
        timestamp updated_at
    }

    SYNC_CONFIGURATIONS {
        bigint id PK
        bigint shop_id FK
        varchar airtable_base_id
        varchar airtable_table_id
        varchar airtable_view_id
        varchar shopify_blog_id
        jsonb field_mappings
        jsonb sync_rules
        boolean enabled
        timestamp created_at
        timestamp updated_at
    }

    SYNC_LOGS {
        bigint id PK
        bigint shop_id FK
        bigint sync_config_id FK
        varchar airtable_record_id
        varchar shopify_article_id
        varchar event_id
        varchar status
        jsonb article_data
        jsonb error_details
        integer retry_count
        timestamp synced_at
        timestamp created_at
        timestamp updated_at
    }

    WEBHOOK_EVENTS {
        bigint id PK
        bigint shop_id FK
        varchar source
        varchar event_type
        varchar event_id UK
        jsonb payload
        varchar status
        integer retry_count
        jsonb error_details
        timestamp processed_at
        timestamp created_at
        timestamp updated_at
    }

    JOBS {
        bigint id PK
        bigint shop_id FK
        varchar job_type
        varchar queue_name
        varchar status
        jsonb data
        integer attempts
        jsonb error
        timestamp started_at
        timestamp completed_at
        timestamp failed_at
        timestamp created_at
        timestamp updated_at
    }

    AUDIT_LOGS {
        bigint id PK
        bigint shop_id FK
        varchar entity_type
        bigint entity_id
        varchar action
        jsonb changes
        varchar user_id
        varchar ip_address
        timestamp created_at
    }
```

---

## Table Definitions

### 1. shops

Primary tenant table. One record per installed Shopify store.

```sql
CREATE TABLE shops (
    id BIGSERIAL PRIMARY KEY,

    -- Shopify identifiers
    shopify_domain VARCHAR(255) NOT NULL UNIQUE,
    shopify_shop_id VARCHAR(255),

    -- Encrypted access token
    shopify_token TEXT NOT NULL,  -- Encrypted using KMS

    -- OAuth scopes granted
    access_scopes VARCHAR(500) NOT NULL DEFAULT 'write_content',

    -- Setup tracking
    setup_completed BOOLEAN NOT NULL DEFAULT FALSE,

    -- Additional shop metadata (plan, email, etc.)
    shop_metadata JSONB DEFAULT '{}'::jsonb,

    -- Lifecycle tracking
    installed_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    uninstalled_at TIMESTAMP,

    -- Audit timestamps
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- Indexes
CREATE UNIQUE INDEX idx_shops_domain ON shops(shopify_domain);
CREATE INDEX idx_shops_active ON shops(id) WHERE uninstalled_at IS NULL;
CREATE INDEX idx_shops_setup_incomplete ON shops(id) WHERE setup_completed = FALSE;
CREATE INDEX idx_shops_created_at ON shops(created_at DESC);

-- Comments
COMMENT ON TABLE shops IS 'Primary tenant table - one record per Shopify store';
COMMENT ON COLUMN shops.shopify_token IS 'Encrypted OAuth access token';
COMMENT ON COLUMN shops.shop_metadata IS 'Additional shop info: plan, email, owner, etc.';
```

**Example Data:**
```json
{
    "id": 1,
    "shopify_domain": "example-store.myshopify.com",
    "shopify_shop_id": "12345678",
    "shopify_token": "encrypted:AQICAHi...",
    "access_scopes": "write_content,read_products",
    "setup_completed": true,
    "shop_metadata": {
        "shop_owner": "John Doe",
        "email": "john@example.com",
        "plan_name": "shopify_plus",
        "timezone": "America/New_York"
    },
    "installed_at": "2025-01-15T10:30:00Z",
    "uninstalled_at": null
}
```

---

### 2. api_credentials

Stores encrypted third-party API credentials (Airtable, etc.)

```sql
CREATE TABLE api_credentials (
    id BIGSERIAL PRIMARY KEY,

    -- Foreign key to shop
    shop_id BIGINT NOT NULL REFERENCES shops(id) ON DELETE CASCADE,

    -- Service identifier
    service_name VARCHAR(50) NOT NULL,  -- 'airtable', 'google_sheets', etc.

    -- Encrypted OAuth tokens
    oauth_token TEXT NOT NULL,  -- Encrypted
    refresh_token TEXT,  -- Encrypted

    -- API configuration
    api_endpoint VARCHAR(500),

    -- Service-specific data
    authorized_bases JSONB DEFAULT '[]'::jsonb,  -- For Airtable

    -- Token lifecycle
    token_expires_at TIMESTAMP,

    -- Status
    active BOOLEAN NOT NULL DEFAULT TRUE,

    -- Audit timestamps
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,

    -- Ensure one credential per service per shop
    CONSTRAINT uq_shop_service UNIQUE (shop_id, service_name)
);

-- Indexes
CREATE INDEX idx_api_creds_shop ON api_credentials(shop_id);
CREATE INDEX idx_api_creds_expiry ON api_credentials(token_expires_at)
    WHERE active = TRUE AND token_expires_at IS NOT NULL;
CREATE INDEX idx_api_creds_service ON api_credentials(service_name);

-- Comments
COMMENT ON TABLE api_credentials IS 'Encrypted third-party API credentials';
COMMENT ON COLUMN api_credentials.oauth_token IS 'Encrypted OAuth access token';
COMMENT ON COLUMN api_credentials.refresh_token IS 'Encrypted OAuth refresh token';
COMMENT ON COLUMN api_credentials.authorized_bases IS 'Airtable bases the user authorized';
```

**Example Data:**
```json
{
    "id": 1,
    "shop_id": 1,
    "service_name": "airtable",
    "oauth_token": "encrypted:AQICAHi...",
    "refresh_token": "encrypted:BRJDCBj...",
    "api_endpoint": "https://api.airtable.com/v0",
    "authorized_bases": [
        {
            "id": "appXXXXXXXXXXXXXX",
            "name": "Content Management",
            "permissionLevel": "edit"
        }
    ],
    "token_expires_at": "2025-02-15T10:30:00Z",
    "active": true
}
```

---

### 3. sync_configurations

Defines how articles should be synced from Airtable to Shopify

```sql
CREATE TABLE sync_configurations (
    id BIGSERIAL PRIMARY KEY,

    -- Foreign key to shop
    shop_id BIGINT NOT NULL REFERENCES shops(id) ON DELETE CASCADE,

    -- Airtable configuration
    airtable_base_id VARCHAR(255) NOT NULL,
    airtable_table_id VARCHAR(255) NOT NULL,
    airtable_view_id VARCHAR(255),  -- Optional: sync only specific view

    -- Shopify configuration
    shopify_blog_id VARCHAR(255) NOT NULL,

    -- Field mappings (Airtable field -> Shopify field)
    field_mappings JSONB NOT NULL DEFAULT '{
        "title": "Title",
        "body": "Content",
        "author": "Author",
        "tags": "Tags",
        "status": "Status",
        "image": "Featured Image"
    }'::jsonb,

    -- Sync rules and filters
    sync_rules JSONB NOT NULL DEFAULT '{
        "trigger_field": "Status",
        "trigger_value": "Generate",
        "publish_immediately": false,
        "default_author": "Admin"
    }'::jsonb,

    -- Enable/disable sync
    enabled BOOLEAN NOT NULL DEFAULT TRUE,

    -- Audit timestamps
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,

    -- One config per base/table combination per shop
    CONSTRAINT uq_shop_base_table UNIQUE (shop_id, airtable_base_id, airtable_table_id)
);

-- Indexes
CREATE INDEX idx_sync_config_shop ON sync_configurations(shop_id);
CREATE INDEX idx_sync_config_enabled ON sync_configurations(shop_id, enabled)
    WHERE enabled = TRUE;
CREATE INDEX idx_sync_config_base ON sync_configurations(airtable_base_id, airtable_table_id);

-- Comments
COMMENT ON TABLE sync_configurations IS 'Defines how articles sync from Airtable to Shopify';
COMMENT ON COLUMN sync_configurations.field_mappings IS 'Maps Airtable fields to Shopify article properties';
COMMENT ON COLUMN sync_configurations.sync_rules IS 'Rules for when and how to sync';
```

**Example Data:**
```json
{
    "id": 1,
    "shop_id": 1,
    "airtable_base_id": "appXXXXXXXXXXXXXX",
    "airtable_table_id": "tblYYYYYYYYYYYYYY",
    "airtable_view_id": "viwZZZZZZZZZZZZZZ",
    "shopify_blog_id": "gid://shopify/Blog/123456",
    "field_mappings": {
        "title": "Article Title",
        "body": "Content (HTML)",
        "author": "Author Name",
        "tags": "Tags",
        "status": "Publishing Status",
        "image": "Featured Image",
        "excerpt": "Summary",
        "seo_title": "SEO Title",
        "seo_description": "SEO Description"
    },
    "sync_rules": {
        "trigger_field": "Publishing Status",
        "trigger_value": "Ready to Publish",
        "publish_immediately": false,
        "default_author": "Content Team",
        "exclude_tags": ["Draft", "Internal"],
        "image_alt_text_field": "Image Alt Text",
        "handle_field": "URL Slug"
    },
    "enabled": true
}
```

---

### 4. sync_logs

Records every sync operation for audit and troubleshooting

```sql
CREATE TABLE sync_logs (
    id BIGSERIAL PRIMARY KEY,

    -- Foreign keys
    shop_id BIGINT NOT NULL REFERENCES shops(id) ON DELETE CASCADE,
    sync_config_id BIGINT REFERENCES sync_configurations(id) ON DELETE SET NULL,

    -- Airtable identifiers
    airtable_record_id VARCHAR(255) NOT NULL,

    -- Shopify identifiers
    shopify_article_id VARCHAR(255),  -- NULL if creation failed

    -- Webhook event tracking
    event_id VARCHAR(255),  -- For idempotency

    -- Status tracking
    status VARCHAR(50) NOT NULL,  -- 'pending', 'processing', 'success', 'failed'

    -- Data snapshot
    article_data JSONB,  -- Article data at time of sync

    -- Error tracking
    error_details JSONB,  -- Error message, stack trace, etc.
    retry_count INTEGER NOT NULL DEFAULT 0,

    -- Timing
    synced_at TIMESTAMP,

    -- Audit timestamps
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,

    -- Performance tracking
    duration_ms INTEGER,  -- How long the sync took

    -- Ensure idempotency: one sync per record per event
    CONSTRAINT uq_record_event UNIQUE (airtable_record_id, event_id)
);

-- Indexes
CREATE INDEX idx_sync_logs_shop ON sync_logs(shop_id, created_at DESC);
CREATE INDEX idx_sync_logs_config ON sync_logs(sync_config_id, created_at DESC);
CREATE INDEX idx_sync_logs_record ON sync_logs(airtable_record_id);
CREATE INDEX idx_sync_logs_article ON sync_logs(shopify_article_id) WHERE shopify_article_id IS NOT NULL;
CREATE INDEX idx_sync_logs_status ON sync_logs(status, created_at DESC);
CREATE INDEX idx_sync_logs_failed ON sync_logs(shop_id, status, retry_count)
    WHERE status = 'failed' AND retry_count < 5;
CREATE INDEX idx_sync_logs_event ON sync_logs(event_id) WHERE event_id IS NOT NULL;

-- Comments
COMMENT ON TABLE sync_logs IS 'Audit log of all sync operations';
COMMENT ON COLUMN sync_logs.event_id IS 'Webhook event ID for idempotency checking';
COMMENT ON COLUMN sync_logs.article_data IS 'Snapshot of article data at sync time';
COMMENT ON COLUMN sync_logs.error_details IS 'Error info if sync failed';
```

**Example Data:**
```json
{
    "id": 1,
    "shop_id": 1,
    "sync_config_id": 1,
    "airtable_record_id": "recXXXXXXXXXXXXXX",
    "shopify_article_id": "gid://shopify/Article/789012",
    "event_id": "evt_abc123xyz",
    "status": "success",
    "article_data": {
        "title": "How to Use Shopify Apps",
        "body": "<h1>Getting Started</h1><p>...</p>",
        "author": "John Doe",
        "tags": ["Tutorial", "Getting Started"],
        "published": true
    },
    "error_details": null,
    "retry_count": 0,
    "synced_at": "2025-01-15T10:35:00Z",
    "duration_ms": 1250
}
```

**Failed Sync Example:**
```json
{
    "status": "failed",
    "error_details": {
        "error_type": "RateLimitError",
        "status_code": 429,
        "message": "Exceeded GraphQL rate limit",
        "retry_after": 30,
        "shopify_request_id": "xxxx-yyyy-zzzz"
    },
    "retry_count": 2
}
```

---

### 5. webhook_events

Stores all incoming webhook events from external services

```sql
CREATE TABLE webhook_events (
    id BIGSERIAL PRIMARY KEY,

    -- Foreign key to shop
    shop_id BIGINT REFERENCES shops(id) ON DELETE CASCADE,

    -- Event metadata
    source VARCHAR(50) NOT NULL,  -- 'airtable', 'shopify', etc.
    event_type VARCHAR(100) NOT NULL,  -- 'record.created', 'app.uninstalled', etc.
    event_id VARCHAR(255) NOT NULL UNIQUE,  -- External event ID for deduplication

    -- Webhook payload
    payload JSONB NOT NULL,

    -- Processing status
    status VARCHAR(50) NOT NULL DEFAULT 'pending',  -- 'pending', 'processing', 'completed', 'failed'
    retry_count INTEGER NOT NULL DEFAULT 0,

    -- Error tracking
    error_details JSONB,

    -- Timing
    processed_at TIMESTAMP,

    -- Audit timestamps
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- Indexes
CREATE UNIQUE INDEX idx_webhook_events_event_id ON webhook_events(event_id);
CREATE INDEX idx_webhook_events_shop ON webhook_events(shop_id, created_at DESC);
CREATE INDEX idx_webhook_events_pending ON webhook_events(status, created_at)
    WHERE status IN ('pending', 'processing');
CREATE INDEX idx_webhook_events_source ON webhook_events(source, event_type);
CREATE INDEX idx_webhook_events_failed ON webhook_events(status, retry_count)
    WHERE status = 'failed';

-- Comments
COMMENT ON TABLE webhook_events IS 'All incoming webhook events for deduplication and audit';
COMMENT ON COLUMN webhook_events.event_id IS 'External event ID - ensures we process each webhook only once';
```

**Example Data:**
```json
{
    "id": 1,
    "shop_id": 1,
    "source": "airtable",
    "event_type": "record.updated",
    "event_id": "evt_abc123xyz",
    "payload": {
        "baseId": "appXXXXXXXXXXXXXX",
        "tableId": "tblYYYYYYYYYYYYYY",
        "recordId": "recZZZZZZZZZZZZZZ",
        "changedFields": ["Status", "Title"],
        "timestamp": "2025-01-15T10:30:00Z"
    },
    "status": "completed",
    "retry_count": 0,
    "error_details": null,
    "processed_at": "2025-01-15T10:30:02Z"
}
```

---

### 6. jobs

Background job queue tracking (supplements Redis queue)

```sql
CREATE TABLE jobs (
    id BIGSERIAL PRIMARY KEY,

    -- Foreign key to shop
    shop_id BIGINT NOT NULL REFERENCES shops(id) ON DELETE CASCADE,

    -- Job metadata
    job_type VARCHAR(100) NOT NULL,  -- 'sync_article', 'reconciliation', 'polling', etc.
    queue_name VARCHAR(100) NOT NULL,  -- Redis queue name

    -- Status
    status VARCHAR(50) NOT NULL DEFAULT 'pending',  -- 'pending', 'active', 'completed', 'failed'

    -- Job data
    data JSONB NOT NULL DEFAULT '{}'::jsonb,

    -- Retry tracking
    attempts INTEGER NOT NULL DEFAULT 0,

    -- Error tracking
    error JSONB,

    -- Timing
    started_at TIMESTAMP,
    completed_at TIMESTAMP,
    failed_at TIMESTAMP,

    -- Audit timestamps
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,

    -- Performance tracking
    duration_ms INTEGER
);

-- Indexes
CREATE INDEX idx_jobs_shop ON jobs(shop_id, created_at DESC);
CREATE INDEX idx_jobs_status ON jobs(status, created_at DESC);
CREATE INDEX idx_jobs_type ON jobs(job_type, status);
CREATE INDEX idx_jobs_queue ON jobs(queue_name, status);
CREATE INDEX idx_jobs_failed ON jobs(status, attempts) WHERE status = 'failed';

-- Partitioning by month for performance (optional)
-- CREATE TABLE jobs_2025_01 PARTITION OF jobs FOR VALUES FROM ('2025-01-01') TO ('2025-02-01');

-- Comments
COMMENT ON TABLE jobs IS 'Background job tracking for monitoring and debugging';
COMMENT ON COLUMN jobs.data IS 'Job payload and parameters';
```

**Example Data:**
```json
{
    "id": 1,
    "shop_id": 1,
    "job_type": "sync_article",
    "queue_name": "shop-1-sync",
    "status": "completed",
    "data": {
        "airtable_record_id": "recXXXXXXXXXXXXXX",
        "event_id": "evt_abc123",
        "config_id": 1,
        "priority": "normal"
    },
    "attempts": 1,
    "error": null,
    "started_at": "2025-01-15T10:30:00Z",
    "completed_at": "2025-01-15T10:30:01Z",
    "duration_ms": 1250
}
```

---

### 7. audit_logs

Comprehensive audit trail for security and compliance

```sql
CREATE TABLE audit_logs (
    id BIGSERIAL PRIMARY KEY,

    -- Foreign key to shop
    shop_id BIGINT REFERENCES shops(id) ON DELETE CASCADE,

    -- Entity being modified
    entity_type VARCHAR(100) NOT NULL,  -- 'shop', 'sync_config', 'credential', etc.
    entity_id BIGINT,

    -- Action performed
    action VARCHAR(50) NOT NULL,  -- 'created', 'updated', 'deleted', 'accessed'

    -- Change details
    changes JSONB,  -- Before/after values

    -- User context
    user_id VARCHAR(255),  -- Shop owner ID or admin user
    ip_address INET,
    user_agent TEXT,

    -- Timestamp
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- Indexes
CREATE INDEX idx_audit_logs_shop ON audit_logs(shop_id, created_at DESC);
CREATE INDEX idx_audit_logs_entity ON audit_logs(entity_type, entity_id, created_at DESC);
CREATE INDEX idx_audit_logs_action ON audit_logs(action, created_at DESC);
CREATE INDEX idx_audit_logs_user ON audit_logs(user_id, created_at DESC);

-- Partitioning by month recommended for high-volume systems
-- CREATE TABLE audit_logs_2025_01 PARTITION OF audit_logs FOR VALUES FROM ('2025-01-01') TO ('2025-02-01');

-- Comments
COMMENT ON TABLE audit_logs IS 'Comprehensive audit trail for security and compliance';
COMMENT ON COLUMN audit_logs.changes IS 'Before/after values for updates';
```

**Example Data:**
```json
{
    "id": 1,
    "shop_id": 1,
    "entity_type": "sync_configuration",
    "entity_id": 1,
    "action": "updated",
    "changes": {
        "before": {
            "enabled": true,
            "sync_rules": {"trigger_value": "Publish"}
        },
        "after": {
            "enabled": true,
            "sync_rules": {"trigger_value": "Ready to Publish"}
        }
    },
    "user_id": "shop_owner_123",
    "ip_address": "192.168.1.1",
    "user_agent": "Mozilla/5.0...",
    "created_at": "2025-01-15T10:30:00Z"
}
```

---

## Migrations

### Initial Migration

```sql
-- migration_001_initial_schema.sql

BEGIN;

-- Enable extensions
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS "pgcrypto";

-- Create shops table
CREATE TABLE shops (
    id BIGSERIAL PRIMARY KEY,
    shopify_domain VARCHAR(255) NOT NULL UNIQUE,
    shopify_shop_id VARCHAR(255),
    shopify_token TEXT NOT NULL,
    access_scopes VARCHAR(500) NOT NULL DEFAULT 'write_content',
    setup_completed BOOLEAN NOT NULL DEFAULT FALSE,
    shop_metadata JSONB DEFAULT '{}'::jsonb,
    installed_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    uninstalled_at TIMESTAMP,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE UNIQUE INDEX idx_shops_domain ON shops(shopify_domain);
CREATE INDEX idx_shops_active ON shops(id) WHERE uninstalled_at IS NULL;

-- Create api_credentials table
CREATE TABLE api_credentials (
    id BIGSERIAL PRIMARY KEY,
    shop_id BIGINT NOT NULL REFERENCES shops(id) ON DELETE CASCADE,
    service_name VARCHAR(50) NOT NULL,
    oauth_token TEXT NOT NULL,
    refresh_token TEXT,
    api_endpoint VARCHAR(500),
    authorized_bases JSONB DEFAULT '[]'::jsonb,
    token_expires_at TIMESTAMP,
    active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT uq_shop_service UNIQUE (shop_id, service_name)
);

CREATE INDEX idx_api_creds_shop ON api_credentials(shop_id);
CREATE INDEX idx_api_creds_expiry ON api_credentials(token_expires_at)
    WHERE active = TRUE AND token_expires_at IS NOT NULL;

-- Create sync_configurations table
CREATE TABLE sync_configurations (
    id BIGSERIAL PRIMARY KEY,
    shop_id BIGINT NOT NULL REFERENCES shops(id) ON DELETE CASCADE,
    airtable_base_id VARCHAR(255) NOT NULL,
    airtable_table_id VARCHAR(255) NOT NULL,
    airtable_view_id VARCHAR(255),
    shopify_blog_id VARCHAR(255) NOT NULL,
    field_mappings JSONB NOT NULL DEFAULT '{"title": "Title", "body": "Content"}'::jsonb,
    sync_rules JSONB NOT NULL DEFAULT '{"trigger_field": "Status", "trigger_value": "Generate"}'::jsonb,
    enabled BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT uq_shop_base_table UNIQUE (shop_id, airtable_base_id, airtable_table_id)
);

CREATE INDEX idx_sync_config_shop ON sync_configurations(shop_id);
CREATE INDEX idx_sync_config_enabled ON sync_configurations(shop_id, enabled) WHERE enabled = TRUE;

-- Create sync_logs table
CREATE TABLE sync_logs (
    id BIGSERIAL PRIMARY KEY,
    shop_id BIGINT NOT NULL REFERENCES shops(id) ON DELETE CASCADE,
    sync_config_id BIGINT REFERENCES sync_configurations(id) ON DELETE SET NULL,
    airtable_record_id VARCHAR(255) NOT NULL,
    shopify_article_id VARCHAR(255),
    event_id VARCHAR(255),
    status VARCHAR(50) NOT NULL,
    article_data JSONB,
    error_details JSONB,
    retry_count INTEGER NOT NULL DEFAULT 0,
    synced_at TIMESTAMP,
    duration_ms INTEGER,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT uq_record_event UNIQUE (airtable_record_id, event_id)
);

CREATE INDEX idx_sync_logs_shop ON sync_logs(shop_id, created_at DESC);
CREATE INDEX idx_sync_logs_record ON sync_logs(airtable_record_id);
CREATE INDEX idx_sync_logs_status ON sync_logs(status, created_at DESC);

-- Create webhook_events table
CREATE TABLE webhook_events (
    id BIGSERIAL PRIMARY KEY,
    shop_id BIGINT REFERENCES shops(id) ON DELETE CASCADE,
    source VARCHAR(50) NOT NULL,
    event_type VARCHAR(100) NOT NULL,
    event_id VARCHAR(255) NOT NULL UNIQUE,
    payload JSONB NOT NULL,
    status VARCHAR(50) NOT NULL DEFAULT 'pending',
    retry_count INTEGER NOT NULL DEFAULT 0,
    error_details JSONB,
    processed_at TIMESTAMP,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE UNIQUE INDEX idx_webhook_events_event_id ON webhook_events(event_id);
CREATE INDEX idx_webhook_events_shop ON webhook_events(shop_id, created_at DESC);
CREATE INDEX idx_webhook_events_pending ON webhook_events(status, created_at)
    WHERE status IN ('pending', 'processing');

-- Create jobs table
CREATE TABLE jobs (
    id BIGSERIAL PRIMARY KEY,
    shop_id BIGINT NOT NULL REFERENCES shops(id) ON DELETE CASCADE,
    job_type VARCHAR(100) NOT NULL,
    queue_name VARCHAR(100) NOT NULL,
    status VARCHAR(50) NOT NULL DEFAULT 'pending',
    data JSONB NOT NULL DEFAULT '{}'::jsonb,
    attempts INTEGER NOT NULL DEFAULT 0,
    error JSONB,
    started_at TIMESTAMP,
    completed_at TIMESTAMP,
    failed_at TIMESTAMP,
    duration_ms INTEGER,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_jobs_shop ON jobs(shop_id, created_at DESC);
CREATE INDEX idx_jobs_status ON jobs(status, created_at DESC);
CREATE INDEX idx_jobs_type ON jobs(job_type, status);

-- Create audit_logs table
CREATE TABLE audit_logs (
    id BIGSERIAL PRIMARY KEY,
    shop_id BIGINT REFERENCES shops(id) ON DELETE CASCADE,
    entity_type VARCHAR(100) NOT NULL,
    entity_id BIGINT,
    action VARCHAR(50) NOT NULL,
    changes JSONB,
    user_id VARCHAR(255),
    ip_address INET,
    user_agent TEXT,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_audit_logs_shop ON audit_logs(shop_id, created_at DESC);
CREATE INDEX idx_audit_logs_entity ON audit_logs(entity_type, entity_id, created_at DESC);

-- Create updated_at trigger function
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = CURRENT_TIMESTAMP;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Apply updated_at trigger to all relevant tables
CREATE TRIGGER update_shops_updated_at BEFORE UPDATE ON shops
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_api_credentials_updated_at BEFORE UPDATE ON api_credentials
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_sync_configurations_updated_at BEFORE UPDATE ON sync_configurations
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_sync_logs_updated_at BEFORE UPDATE ON sync_logs
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_webhook_events_updated_at BEFORE UPDATE ON webhook_events
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_jobs_updated_at BEFORE UPDATE ON jobs
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

COMMIT;
```

---

## Query Examples

### Common Queries

#### 1. Get active shops with Airtable credentials

```sql
SELECT
    s.id,
    s.shopify_domain,
    s.installed_at,
    ac.authorized_bases,
    ac.token_expires_at
FROM shops s
INNER JOIN api_credentials ac ON s.id = ac.shop_id
WHERE s.uninstalled_at IS NULL
    AND ac.service_name = 'airtable'
    AND ac.active = TRUE
ORDER BY s.created_at DESC;
```

#### 2. Get sync statistics for a shop

```sql
SELECT
    shop_id,
    COUNT(*) as total_syncs,
    COUNT(*) FILTER (WHERE status = 'success') as successful,
    COUNT(*) FILTER (WHERE status = 'failed') as failed,
    COUNT(*) FILTER (WHERE status = 'pending') as pending,
    AVG(duration_ms) FILTER (WHERE status = 'success') as avg_duration_ms,
    MAX(synced_at) as last_sync
FROM sync_logs
WHERE shop_id = 1
    AND created_at > NOW() - INTERVAL '30 days'
GROUP BY shop_id;
```

#### 3. Find failed syncs that need retry

```sql
SELECT
    sl.id,
    sl.shop_id,
    sl.airtable_record_id,
    sl.error_details,
    sl.retry_count,
    sl.created_at
FROM sync_logs sl
WHERE sl.status = 'failed'
    AND sl.retry_count < 5
    AND sl.error_details->>'error_type' NOT IN ('AuthenticationError', 'ValidationError')
ORDER BY sl.created_at ASC
LIMIT 100;
```

#### 4. Get pending webhook events

```sql
SELECT
    we.id,
    we.shop_id,
    we.source,
    we.event_type,
    we.payload,
    we.created_at,
    s.shopify_domain
FROM webhook_events we
INNER JOIN shops s ON we.shop_id = s.id
WHERE we.status = 'pending'
    AND we.created_at > NOW() - INTERVAL '1 hour'
ORDER BY we.created_at ASC;
```

#### 5. Reconciliation query - find missing articles

```sql
-- Articles in Airtable marked as "Published" but not in sync_logs
SELECT
    sc.shop_id,
    sc.airtable_base_id,
    sc.airtable_table_id,
    COUNT(*) as missing_count
FROM sync_configurations sc
LEFT JOIN sync_logs sl ON sc.id = sl.sync_config_id
    AND sl.status = 'success'
WHERE sc.enabled = TRUE
    AND sl.id IS NULL
GROUP BY sc.shop_id, sc.airtable_base_id, sc.airtable_table_id;
```

#### 6. Performance monitoring - slowest syncs

```sql
SELECT
    sl.shop_id,
    s.shopify_domain,
    sl.airtable_record_id,
    sl.shopify_article_id,
    sl.duration_ms,
    sl.synced_at,
    sl.article_data->>'title' as article_title
FROM sync_logs sl
INNER JOIN shops s ON sl.shop_id = s.id
WHERE sl.status = 'success'
    AND sl.duration_ms > 5000  -- Slower than 5 seconds
    AND sl.synced_at > NOW() - INTERVAL '7 days'
ORDER BY sl.duration_ms DESC
LIMIT 50;
```

---

## Data Retention Policy

### Retention Periods

| Table | Retention | Reason |
|-------|-----------|--------|
| shops | Indefinite | Core tenant data |
| api_credentials | Until shop uninstall + 48h | GDPR compliance |
| sync_configurations | Until shop uninstall + 48h | Configuration history |
| sync_logs | 90 days | Troubleshooting window |
| webhook_events | 30 days | Recent history only |
| jobs | 30 days | Recent history only |
| audit_logs | 1 year | Compliance requirement |

### Cleanup Queries

```sql
-- Clean up old sync logs (run daily)
DELETE FROM sync_logs
WHERE created_at < NOW() - INTERVAL '90 days';

-- Clean up old webhook events (run daily)
DELETE FROM webhook_events
WHERE created_at < NOW() - INTERVAL '30 days';

-- Clean up old jobs (run daily)
DELETE FROM jobs
WHERE created_at < NOW() - INTERVAL '30 days';

-- Clean up old audit logs (run monthly)
DELETE FROM audit_logs
WHERE created_at < NOW() - INTERVAL '1 year';

-- GDPR: Clean up uninstalled shop data (run daily)
DELETE FROM shops
WHERE uninstalled_at < NOW() - INTERVAL '48 hours';
-- This will cascade delete to all related tables
```

---

## Backup Strategy

### Backup Schedule

- **Full backup:** Daily at 2:00 AM UTC
- **Incremental backup:** Every 4 hours
- **Transaction log backup:** Every 15 minutes
- **Retention:** 30 days for full, 7 days for incremental

### Backup Commands

```bash
# Full backup
pg_dump -Fc -f backup_$(date +%Y%m%d).dump shopify_airtable_app

# Restore
pg_restore -d shopify_airtable_app backup_20250115.dump

# Point-in-time recovery
pg_restore -d shopify_airtable_app -T 2025-01-15T10:30:00 backup_20250115.dump
```

---

## Performance Optimization

### Connection Pooling

```javascript
// Node.js with pg-pool
const { Pool } = require('pg');

const pool = new Pool({
  host: process.env.DB_HOST,
  port: 5432,
  database: process.env.DB_NAME,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  max: 20,  // Maximum pool size
  min: 5,   // Minimum pool size
  idleTimeoutMillis: 30000,
  connectionTimeoutMillis: 2000,
});
```

### Query Optimization

1. **Use indexes** for all foreign keys and frequently queried columns
2. **Avoid N+1 queries** with proper joins or batch loading
3. **Use prepared statements** for repeated queries
4. **Paginate** large result sets
5. **Use EXPLAIN ANALYZE** to identify slow queries

### Monitoring Queries

```sql
-- Find slow queries
SELECT
    query,
    mean_exec_time,
    calls
FROM pg_stat_statements
WHERE mean_exec_time > 1000  -- Slower than 1 second
ORDER BY mean_exec_time DESC
LIMIT 20;

-- Find missing indexes
SELECT
    schemaname,
    tablename,
    attname,
    n_distinct,
    correlation
FROM pg_stats
WHERE schemaname = 'public'
    AND n_distinct > 100
    AND correlation < 0.1;

-- Connection pool status
SELECT
    count(*) as connections,
    state
FROM pg_stat_activity
WHERE datname = 'shopify_airtable_app'
GROUP BY state;
```

---

## Security Considerations

### 1. Encryption at Rest

- Use AWS RDS encryption or PostgreSQL pgcrypto extension
- Encrypt sensitive columns: `shopify_token`, `oauth_token`, `refresh_token`
- Never log decrypted credentials

### 2. Encryption in Transit

- Enforce SSL/TLS for all database connections
- Use certificate verification

```javascript
const pool = new Pool({
  ssl: {
    require: true,
    rejectUnauthorized: true,
    ca: fs.readFileSync('/path/to/ca-certificate.crt').toString(),
  }
});
```

### 3. Access Control

- Use separate database users for different components:
  - `app_user`: Read/write for application
  - `worker_user`: Limited to job processing
  - `readonly_user`: Analytics and reporting
  - `admin_user`: Schema migrations only

```sql
-- Create application user
CREATE USER app_user WITH PASSWORD 'strong_password';
GRANT SELECT, INSERT, UPDATE ON ALL TABLES IN SCHEMA public TO app_user;
GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA public TO app_user;

-- Create readonly user
CREATE USER readonly_user WITH PASSWORD 'strong_password';
GRANT SELECT ON ALL TABLES IN SCHEMA public TO readonly_user;
```

### 4. Row-Level Security (Optional)

```sql
-- Enable RLS on shops table
ALTER TABLE shops ENABLE ROW LEVEL SECURITY;

-- Create policy: users can only see their own shop
CREATE POLICY shop_isolation ON shops
    FOR ALL
    TO app_user
    USING (id = current_setting('app.current_shop_id')::bigint);
```

---

## Testing Strategy

### 1. Unit Tests

Test individual models and constraints:

```javascript
describe('Shop Model', () => {
  it('should require shopify_domain', async () => {
    const shop = new Shop({ shopify_token: 'encrypted_token' });
    await expect(shop.save()).rejects.toThrow('shopify_domain required');
  });

  it('should enforce unique shopify_domain', async () => {
    await Shop.create({ shopify_domain: 'test.myshopify.com', shopify_token: 'token' });
    await expect(
      Shop.create({ shopify_domain: 'test.myshopify.com', shopify_token: 'token2' })
    ).rejects.toThrow('duplicate key');
  });
});
```

### 2. Integration Tests

Test multi-table operations:

```javascript
describe('Sync Log Creation', () => {
  it('should create sync log with all relationships', async () => {
    const shop = await Shop.create({ shopify_domain: 'test.myshopify.com', shopify_token: 'token' });
    const config = await SyncConfiguration.create({ shop_id: shop.id, /* ... */ });

    const syncLog = await SyncLog.create({
      shop_id: shop.id,
      sync_config_id: config.id,
      airtable_record_id: 'recXXX',
      status: 'success'
    });

    expect(syncLog.id).toBeDefined();
    expect(syncLog.shop_id).toBe(shop.id);
  });
});
```

### 3. Performance Tests

Test query performance under load:

```javascript
describe('Query Performance', () => {
  beforeAll(async () => {
    // Seed 10,000 sync logs
    await seedSyncLogs(10000);
  });

  it('should fetch shop sync logs in <100ms', async () => {
    const start = Date.now();
    const logs = await SyncLog.findAll({ where: { shop_id: 1 }, limit: 50 });
    const duration = Date.now() - start;

    expect(duration).toBeLessThan(100);
    expect(logs.length).toBe(50);
  });
});
```

---

## Summary

This database schema provides:

✅ **Multi-tenant isolation** - All data scoped to shops
✅ **Security** - Encrypted credentials, audit logs
✅ **Performance** - Strategic indexes, optimized queries
✅ **Reliability** - Foreign keys, constraints, idempotency
✅ **Observability** - Comprehensive logging and tracking
✅ **Scalability** - Designed for thousands of shops
✅ **Compliance** - GDPR-ready with data retention policies

The schema supports all features outlined in the technical feasibility report and follows PostgreSQL best practices.

---

**Document Version:** 1.0
**Last Updated:** 2025-10-31
**Owner:** Development Team
