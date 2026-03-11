# Cloudflare Essentials

> **Skill ID**: `core/cloudflare-essentials`  
> **Tags**: `cloudflare`, `core`, `essential`  
> **Difficulty**: Beginner  
> **Dependencies**: None  
> **Related**: `cloudflare/d1-database`, `cloudflare/r2-storage`, `cloudflare/workers-constraints`

## Description

Essential Cloudflare concepts for Payload CMS deployments. Non-negotiable rules and platform constraints.

## When to Use

- Deploying Payload to Cloudflare Pages
- Understanding edge runtime limitations
- Choosing storage and database solutions

## Non-Negotiable Rules

| ❌ NEVER | ✅ ALWAYS |
|----------|----------|
| MongoDB, PostgreSQL | D1 (SQLite) |
| S3, Cloudinary | R2 storage |
| ISR `revalidate: N` | `revalidateTag` / `revalidatePath` |
| `sharp` image processing | Native formats or Cloudflare Images |
| `middleware.ts` | Edge functions or route handlers |
| Node.js `fs`, `crypto` | Web APIs or Cloudflare bindings |

## Stack Overview

```
┌─────────────────────────────────────┐
│      Cloudflare Pages (CDN)        │
├─────────────────────────────────────┤
│   Next.js App Router + Payload     │
├───────────────┬─────────────────────┤
│     D1        │        R2           │
│  (Database)   │     (Storage)       │
└───────────────┴─────────────────────┘
```

## Bindings Access

```typescript
// wrangler.toml
[[d1_databases]]
binding = "DB"
database_name = "my-db"
database_id = "xxx"

[[r2_buckets]]
binding = "BUCKET"
bucket_name = "my-bucket"

// Access in code
export async function handler({ env }) {
  const db = env.DB
  const bucket = env.BUCKET
}
```

## Edge Runtime Constraints

1. **No filesystem access**: Use R2 for files
2. **Limited CPU time**: 30s max for Workers
3. **No native modules**: Pure JS/WASM only
4. **Cold starts**: ~0ms (V8 isolates)
5. **Memory**: 128MB per request

## Revalidation Pattern

```typescript
// ✅ Cloudflare-compatible
import { revalidateTag, revalidatePath } from 'next/cache'

// On-demand revalidation
export async function revalidateContent() {
  revalidateTag('posts')
  revalidatePath('/blog')
}

// ❌ NOT compatible with Cloudflare
export const revalidate = 60 // ISR seconds - AVOID
```

## Local Development

```bash
# Use wrangler for local D1/R2
pnpm wrangler pages dev --local

# Or with next dev (limited bindings)
pnpm dev
```

## Deployment

```bash
# Deploy to Cloudflare Pages
pnpm wrangler pages deploy .vercel/output/static

# Or via Git integration (recommended)
git push origin main
```

---
*See `cloudflare/workers-constraints` for detailed limitations*