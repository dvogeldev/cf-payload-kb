# Cloudflare D1 Database

> **Skill ID**: `cloudflare/d1-database`  
> **Tags**: `cloudflare`, `d1`, `database`, `sqlite`  
> **Difficulty**: Intermediate  
> **Dependencies**: `core/cloudflare-essentials`  
> **Related**: `payload/collections`, `cloudflare/bindings`

## Description

Cloudflare D1 (SQLite) database configuration and constraints for Payload CMS.

## When to Use

- Configuring Payload's database adapter
- Understanding D1 limitations
- Migrating from MongoDB to D1

## Payload D1 Configuration

```typescript
// payload.config.ts
import { sqliteAdapter } from '@payloadcms/db-sqlite'

export default buildConfig({
  db: sqliteAdapter({
    client: {
      url: process.env.DATABASE_URL, // or D1 binding
    },
    idType: 'uuid', // ✅ Required for Cloudflare
    // transactionOptions: {}, // Enable if needed
  }),
})
```

## D1 Binding Setup

```toml
# wrangler.toml
[[d1_databases]]
binding = "DB"
database_name = "payload-db"
database_id = "your-database-id"
```

```typescript
// In Cloudflare context
export default {
  async fetch(request, env) {
    const db = env.DB
    const result = await db.prepare('SELECT * FROM posts').all()
    return Response.json(result)
  }
}
```

## D1 Constraints

| Feature | Support | Notes |
|---------|---------|-------|
| UUIDs | ✅ | Use `idType: 'uuid'` |
| Auto-increment | ✅ | Via hooks (see `payload/collections`) |
| Point fields | ❌ | Not supported in SQLite |
| Full transactions | ⚠️ | Limited, disable by default |
| Complex joins | ⚠️ | Keep relationships simple |
| Large blobs | ❌ | Use R2 for files |

## UUID Migration

```typescript
// If migrating from MongoDB ObjectIDs
// 1. Export data
// 2. Transform IDs
// 3. Import with new UUIDs

const transformIds = (doc) => ({
  ...doc,
  id: crypto.randomUUID(),
  // Transform relationship IDs too
})
```

## Query Limitations

```typescript
// ✅ Simple queries work well
await payload.find({
  collection: 'posts',
  where: { status: { equals: 'published' } },
  limit: 10,
})

// ⚠️ Avoid deeply nested relationships
await payload.find({
  collection: 'posts',
  depth: 5, // Too deep for D1
})

// ✅ Prefer shallow depth
await payload.find({
  collection: 'posts',
  depth: 1, // Optimal
})
```

## Local Development

```bash
# Create local D1 database
pnpm wrangler d1 create payload-db

# Run migrations
pnpm wrangler d1 migrations apply payload-db --local

# Execute SQL
pnpm wrangler d1 execute payload-db --local --command "SELECT * FROM posts"
```

## Performance Tips

1. Index frequently queried fields
2. Use `select` to limit returned fields
3. Avoid `depth > 2` in relationships
4. Use query constraints in access control
5. Cache expensive queries

## D1 Pricing (2026)

- **Free**: 5GB storage, 5M reads/day
- **Paid**: $0.75/GB/mo, $0.001/M reads

---
*See `cloudflare/bindings` for binding patterns*