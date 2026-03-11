# Cloudflare Bindings

> **Skill ID**: `cloudflare/bindings`  
> **Tags**: `cloudflare`, `bindings`, `d1`, `r2`, `kv`  
> **Difficulty**: Intermediate  
> **Dependencies**: `core/cloudflare-essentials`  
> **Related**: `cloudflare/d1-database`, `cloudflare/r2-storage`

## Description

Configuring and accessing Cloudflare bindings (D1, R2, KV, etc.) in Payload + Next.js.

## When to Use

- Connecting to Cloudflare services
- Setting up wrangler.toml
- Accessing bindings in server code

## wrangler.toml Configuration

```toml
name = "my-payload-app"
compatibility_date = "2024-01-01"
compatibility_flags = ["nodejs_compat"]

# D1 Database
[[d1_databases]]
binding = "DB"
database_name = "payload-db"
database_id = "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"

# R2 Storage
[[r2_buckets]]
binding = "BUCKET"
bucket_name = "payload-media"

# KV Namespace (for caching)
[[kv_namespaces]]
binding = "CACHE"
id = "xxxxxxxx"

# Environment Variables
[vars]
ENVIRONMENT = "production"

# Secrets (set via wrangler secret put)
# PAYLOAD_SECRET, R2_ACCESS_KEY_ID, etc.
```

## Accessing Bindings

### In Cloudflare Workers

```typescript
export interface Env {
  DB: D1Database
  BUCKET: R2Bucket
  CACHE: KVNamespace
  PAYLOAD_SECRET: string
}

export default {
  async fetch(request: Request, env: Env) {
    // Access D1
    const result = await env.DB.prepare('SELECT * FROM posts').all()
    
    // Access R2
    const file = await env.BUCKET.get('media/image.jpg')
    
    // Access KV
    const cached = await env.CACHE.get('key')
    
    return Response.json(result)
  }
}
```

### In Next.js API Routes (Cloudflare Pages)

```typescript
// app/api/data/route.ts
import { getCloudflareContext } from '@cloudflare/next-on-pages'

export const runtime = 'edge'

export async function GET() {
  const { env } = await getCloudflareContext()
  
  const result = await env.DB.prepare('SELECT * FROM posts').all()
  
  return Response.json(result)
}
```

### In Payload Hooks

```typescript
// Using Payload's built-in D1 adapter
import { getPayload } from 'payload'

// The adapter handles D1 binding automatically
const payload = await getPayload({ config })
const posts = await payload.find({ collection: 'posts' })
```

## Binding Types

### D1 Database

```typescript
interface D1Database {
  prepare(query: string): D1PreparedStatement
  dump(): Promise<ArrayBuffer>
  batch<T>(statements: D1PreparedStatement[]): Promise<D1Result<T>[]>
  exec(query: string): Promise<D1ExecResult>
}

// Usage
const stmt = env.DB.prepare('SELECT * FROM posts WHERE status = ?').bind('published')
const { results } = await stmt.all()
```

### R2 Bucket

```typescript
interface R2Bucket {
  get(key: string): Promise<R2ObjectBody | null>
  put(key: string, value: ReadableStream | ArrayBuffer | string): Promise<R2Object>
  delete(keys: string | string[]): Promise<void>
  list(options?: R2ListOptions): Promise<R2Objects>
}

// Usage
const object = await env.BUCKET.get('media/image.jpg')
if (object) {
  return new Response(object.body, {
    headers: { 'Content-Type': object.httpMetadata?.contentType || 'application/octet-stream' }
  })
}
```

### KV Namespace

```typescript
interface KVNamespace {
  get(key: string, options?: { type: 'text' | 'json' | 'arrayBuffer' }): Promise<any>
  put(key: string, value: string, options?: { expirationTtl?: number }): Promise<void>
  delete(key: string): Promise<void>
  list(options?: { prefix?: string }): Promise<{ keys: { name: string }[] }>
}

// Usage
await env.CACHE.put('settings', JSON.stringify(data), { expirationTtl: 3600 })
const cached = await env.CACHE.get('settings', { type: 'json' })
```

## Local Development

```bash
# wrangler.toml local overrides
[env.development]
d1_databases = [
  { binding = "DB", database_name = "payload-db-dev", database_id = "local" }
]

# Run with local persistence
pnpm wrangler pages dev --local --persist
```

## Secrets Management

```bash
# Set production secrets
pnpm wrangler secret put PAYLOAD_SECRET
pnpm wrangler secret put R2_ACCESS_KEY_ID
pnpm wrangler secret put R2_SECRET_ACCESS_KEY

# List secrets
pnpm wrangler secret list
```

## Environment-Specific Config

```toml
# Production
[env.production]
vars = { ENVIRONMENT = "production" }

# Staging
[env.staging]
vars = { ENVIRONMENT = "staging" }

[[env.staging.d1_databases]]
binding = "DB"
database_name = "payload-db-staging"
database_id = "staging-id"
```

---
*See `cloudflare/d1-database` and `cloudflare/r2-storage` for service-specific details*