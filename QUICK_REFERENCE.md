# Quick Reference Card

> **Quick reference for daily development tasks**

## 🚀 Common Commands

### Development

```bash
# Start everything
npm run dev              # Main app + hot reload
npm run worker           # Background worker
redis-server            # Redis (separate terminal)

# Database
npm run migrate         # Run migrations
npm run migrate:rollback # Rollback last migration
npm run db:seed         # Seed development data
npm run db:reset        # Reset database

# Testing
npm test                # Unit tests
npm run test:watch      # Watch mode
npm run test:integration # Integration tests
npm run test:e2e        # End-to-end tests
npm run test:coverage   # Coverage report

# Code Quality
npm run lint            # ESLint
npm run format          # Prettier
npm run type-check      # TypeScript checking

# Deployment
npm run build           # Production build
npm run deploy:staging  # Deploy to staging
npm run deploy:prod     # Deploy to production
```

---

## 🔑 Environment Variables

### Required

```bash
# Shopify
SHOPIFY_API_KEY=your_api_key
SHOPIFY_API_SECRET=your_api_secret
SHOPIFY_SCOPES=write_content

# Airtable
AIRTABLE_CLIENT_ID=your_client_id
AIRTABLE_CLIENT_SECRET=your_client_secret

# Database
DATABASE_URL=postgresql://user:pass@localhost:5432/shopify_airtable_app

# Redis
REDIS_URL=redis://localhost:6379

# App
NODE_ENV=development
PORT=3000
HOST=https://your-app.ngrok.io
```

### Optional

```bash
# Encryption
AWS_KMS_KEY_ID=your_kms_key_id
ENCRYPTION_KEY=your_32_byte_key

# Monitoring
SENTRY_DSN=your_sentry_dsn
DATADOG_API_KEY=your_datadog_key

# Features
ENABLE_POLLING=true
POLLING_INTERVAL_MS=900000  # 15 minutes
RECONCILIATION_CRON=0 2 * * *  # 2 AM daily
```

---

## 📊 Database Quick Queries

### Shop Management

```sql
-- Active shops
SELECT id, shopify_domain, installed_at
FROM shops WHERE uninstalled_at IS NULL;

-- Shop with credentials
SELECT s.*, ac.service_name, ac.active
FROM shops s
LEFT JOIN api_credentials ac ON s.id = ac.shop_id
WHERE s.id = 1;
```

### Sync Monitoring

```sql
-- Recent syncs
SELECT * FROM sync_logs
WHERE shop_id = 1
ORDER BY created_at DESC
LIMIT 20;

-- Failed syncs
SELECT * FROM sync_logs
WHERE status = 'failed'
  AND retry_count < 5
ORDER BY created_at ASC;

-- Sync stats (last 24h)
SELECT
  status,
  COUNT(*) as count,
  AVG(duration_ms) as avg_duration
FROM sync_logs
WHERE created_at > NOW() - INTERVAL '24 hours'
GROUP BY status;
```

### Webhook Monitoring

```sql
-- Pending webhooks
SELECT * FROM webhook_events
WHERE status = 'pending'
ORDER BY created_at ASC;

-- Failed webhooks
SELECT * FROM webhook_events
WHERE status = 'failed'
ORDER BY created_at DESC
LIMIT 50;
```

---

## 🔧 Redis Commands

### Queue Management

```bash
# Check queue length
redis-cli LLEN queue:shop-123

# View pending jobs
redis-cli LRANGE queue:shop-123 0 10

# Clear queue (careful!)
redis-cli DEL queue:shop-123

# Check all queues
redis-cli KEYS "queue:*"

# Monitor Redis in real-time
redis-cli MONITOR
```

### Cache Management

```bash
# Check cached shop data
redis-cli GET shop:123:data

# Clear all cache (careful!)
redis-cli FLUSHDB

# Check cache hit rate
redis-cli INFO stats | grep keyspace
```

---

## 🎯 API Endpoints

### Health Checks

```bash
curl http://localhost:3000/health
curl http://localhost:3000/health/db
curl http://localhost:3000/health/redis
```

### Shop Management

```bash
# Install app (redirects to Shopify OAuth)
GET /auth?shop=store.myshopify.com

# OAuth callback
GET /auth/callback?code=xxx&shop=store.myshopify.com

# Shop status
GET /api/shop
Authorization: Bearer {session_token}
```

### Airtable Integration

```bash
# Connect Airtable
GET /api/airtable/oauth/start
Authorization: Bearer {session_token}

# OAuth callback
GET /api/airtable/oauth/callback?code=xxx&state=yyy

# List bases
GET /api/airtable/bases
Authorization: Bearer {session_token}
```

### Sync Operations

```bash
# Manual sync trigger
POST /api/sync/trigger
Authorization: Bearer {session_token}
Content-Type: application/json

{
  "airtable_record_id": "recXXXXXXXXXXXXXX"
}

# Sync status
GET /api/sync/status?job_id=123
Authorization: Bearer {session_token}

# Sync history
GET /api/sync/history?limit=50
Authorization: Bearer {session_token}
```

### Webhook Receivers

```bash
# Airtable webhook
POST /webhooks/airtable
Content-Type: application/json

{
  "base": "appXXXXXXXXXXXXXX",
  "table": "tblYYYYYYYYYYYYYY",
  "record": "recZZZZZZZZZZZZZZ"
}

# Shopify webhooks
POST /webhooks/app_uninstalled
POST /webhooks/customers/data_request
POST /webhooks/customers/redact
POST /webhooks/shop/redact
```

---

## 🐛 Debugging

### View Logs

```bash
# Application logs
tail -f logs/application.log

# Worker logs
tail -f logs/worker.log

# Error logs only
tail -f logs/error.log

# Follow all logs
tail -f logs/*.log
```

### Database Debugging

```bash
# Active queries
psql -d shopify_airtable_app -c "
  SELECT pid, query, state, query_start
  FROM pg_stat_activity
  WHERE state != 'idle';"

# Slow queries
psql -d shopify_airtable_app -c "
  SELECT query, mean_exec_time, calls
  FROM pg_stat_statements
  ORDER BY mean_exec_time DESC
  LIMIT 10;"

# Connection count
psql -d shopify_airtable_app -c "
  SELECT count(*), state
  FROM pg_stat_activity
  GROUP BY state;"
```

### Worker Debugging

```bash
# Check Bull queue jobs
node scripts/inspect-queue.js shop-123

# Retry failed jobs
node scripts/retry-failed-jobs.js --shop-id=1

# Clear stuck jobs
node scripts/clear-stuck-jobs.js
```

---

## 🔐 Security

### Encrypt/Decrypt Credentials

```javascript
// Encrypt
const encrypted = await kms.encrypt({
  keyId: process.env.AWS_KMS_KEY_ID,
  plaintext: 'access_token_here'
});

// Decrypt
const decrypted = await kms.decrypt({
  ciphertextBlob: encrypted
});
```

### Generate Secure Keys

```bash
# Generate encryption key
openssl rand -hex 32

# Generate JWT secret
openssl rand -base64 64
```

---

## 📈 Monitoring

### Key Metrics to Watch

| Metric | Warning | Critical | Query |
|--------|---------|----------|-------|
| Error rate | >0.5% | >1% | See Sentry dashboard |
| Queue depth | >500 | >1000 | `redis-cli LLEN queue:*` |
| Sync latency p95 | >60s | >120s | See Datadog |
| DB connections | >80% | >95% | See pg_stat_activity |
| API rate limit | >70% | >90% | See logs/metrics |

### CloudWatch Queries

```
# Error rate
fields @timestamp, @message
| filter @message like /ERROR/
| stats count() by bin(5m)

# Slow syncs
fields @timestamp, duration_ms
| filter duration_ms > 5000
| sort duration_ms desc

# Rate limit hits
fields @timestamp, @message
| filter @message like /429/
| stats count() by shop_id
```

---

## 🚨 Emergency Procedures

### High Error Rate

```bash
# 1. Check Sentry for error types
# 2. Check if external API is down
curl https://status.shopify.com
curl https://status.airtable.com

# 3. Pause workers if needed
sudo systemctl stop worker

# 4. Review recent deployments
git log --oneline -10

# 5. Rollback if needed
npm run rollback
```

### Database Issues

```bash
# 1. Check connection pool
psql -d shopify_airtable_app -c "SELECT * FROM pg_stat_activity;"

# 2. Kill long-running queries
psql -d shopify_airtable_app -c "SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE state = 'active' AND query_start < NOW() - INTERVAL '5 minutes';"

# 3. Check disk space
df -h

# 4. Check locks
psql -d shopify_airtable_app -c "SELECT * FROM pg_locks WHERE NOT granted;"
```

### Queue Backlog

```bash
# 1. Check queue depth
redis-cli KEYS "queue:*" | xargs -I {} redis-cli LLEN {}

# 2. Scale workers
# Increase worker count in deployment config

# 3. Check for stuck jobs
node scripts/inspect-stuck-jobs.js

# 4. Clear dead jobs
node scripts/clear-dead-jobs.js --older-than=24h
```

---

## 🧪 Testing Utilities

### Create Test Shop

```javascript
const shop = await Shop.create({
  shopify_domain: 'test-shop.myshopify.com',
  shopify_token: await encrypt('test_token'),
  access_scopes: 'write_content',
  setup_completed: true
});
```

### Mock Webhook Event

```bash
curl -X POST http://localhost:3000/webhooks/airtable \
  -H 'Content-Type: application/json' \
  -d '{
    "base": "appXXXXXXXXXXXXXX",
    "table": "tblYYYYYYYYYYYYYY",
    "record": "recZZZZZZZZZZZZZZ",
    "timestamp": "2025-01-15T10:30:00Z"
  }'
```

### Seed Development Data

```javascript
// scripts/seed-dev-data.js
await seedShops(10);
await seedSyncConfigs(10);
await seedSyncLogs(1000);
```

---

## 📝 Code Snippets

### Query Shop with All Relations

```javascript
const shop = await Shop.findOne({
  where: { id: shopId },
  include: [
    { model: ApiCredential, where: { active: true } },
    { model: SyncConfiguration, where: { enabled: true } },
    { model: SyncLog, limit: 20, order: [['created_at', 'DESC']] }
  ]
});
```

### Enqueue Sync Job

```javascript
const queue = getQueue(`shop-${shopId}`);

await queue.add('sync-article', {
  shopId,
  airtableRecordId: 'recXXX',
  eventId: 'evt_abc123',
  priority: 'normal'
}, {
  attempts: 5,
  backoff: {
    type: 'exponential',
    delay: 2000
  }
});
```

### Handle Rate Limit

```javascript
async function callShopifyAPI(mutation, variables) {
  try {
    return await shopify.graphql(mutation, variables);
  } catch (error) {
    if (error.statusCode === 429) {
      const retryAfter = error.headers['retry-after'] || 30;
      await sleep(retryAfter * 1000);
      return callShopifyAPI(mutation, variables); // Retry
    }
    throw error;
  }
}
```

---

## 🔗 Useful Links

### Internal

- [Full Documentation](./README.md)
- [Architecture Diagrams](./ARCHITECTURE.md)
- [Database Schema](./DATABASE_SCHEMA.md)
- [Project Plan](./PROJECT_PLAN.md)
- [API Documentation](./docs/API.md)

### External

- [Shopify Admin API](https://shopify.dev/docs/api/admin)
- [Airtable API](https://airtable.com/developers/web/api)
- [Bull Queue](https://github.com/OptimalBits/bull)
- [Sentry Docs](https://docs.sentry.io/)
- [Datadog Docs](https://docs.datadoghq.com/)

### Status Pages

- [Shopify Status](https://status.shopify.com)
- [Airtable Status](https://status.airtable.com)
- [AWS Status](https://status.aws.amazon.com)

---

## 💡 Pro Tips

1. **Always test in incognito mode** before deploying - catches session/cookie issues
2. **Use idempotency keys** for all external API calls
3. **Never log decrypted credentials** - use `[REDACTED]` in logs
4. **Monitor rate limits proactively** - don't wait for 429 errors
5. **Set up alerts before problems occur** - be proactive not reactive
6. **Document all workarounds** - future you will thank you
7. **Test webhook failures regularly** - ensure fallback mechanisms work
8. **Keep dependencies updated** - security vulnerabilities are real
9. **Use database transactions** for multi-step operations
10. **Always include shop_id in logs** - essential for multi-tenant debugging

---

**Version:** 1.0
**Last Updated:** 2025-10-31
**Maintained By:** Development Team
