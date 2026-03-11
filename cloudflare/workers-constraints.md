# Cloudflare Workers Constraints

> **Skill ID**: `cloudflare/workers-constraints`  
> **Tags**: `cloudflare`, `workers`, `edge`, `limitations`  
> **Difficulty**: Intermediate  
> **Dependencies**: `core/cloudflare-essentials`  
> **Related**: `cloudflare/bindings`, `troubleshooting/cloudflare-errors`

## Description

Cloudflare Workers runtime constraints and what to avoid in Payload + Next.js apps.

## When to Use

- Debugging runtime errors on Cloudflare
- Understanding edge limitations
- Choosing compatible libraries

## Runtime Constraints

| Resource | Limit |
|----------|-------|
| CPU time | 30s (Workers), 120s (Pages Functions) |
| Memory | 128MB per request |
| Script size | 10MB (after compression) |
| Subrequests | 50 per request |
| Environment vars | 64 total, 5KB each |

## Forbidden APIs

```typescript
// ❌ Node.js APIs - NOT available
import fs from 'fs'
import path from 'path'
import crypto from 'crypto'
import { exec } from 'child_process'

// ❌ Native modules - NOT available
import sharp from 'sharp'
import bcrypt from 'bcrypt'

// ❌ These patterns fail
process.cwd()
process.env.NODE_ENV // Use ENVIRONMENT instead
__dirname
__filename
```

## Web API Alternatives

```typescript
// ✅ Use Web Crypto API
const uuid = crypto.randomUUID()
const hash = await crypto.subtle.digest('SHA-256', data)

// ✅ Use fetch API
const response = await fetch('https://api.example.com')

// ✅ Use TextEncoder/TextDecoder
const encoder = new TextEncoder()
const bytes = encoder.encode('hello')

// ✅ Use URL API
const url = new URL('/path', 'https://example.com')
```

## Middleware Limitations

```typescript
// ❌ middleware.ts does NOT run on Cloudflare Pages
// src/middleware.ts - AVOID

export function middleware(request) {
  // This won't execute on Cloudflare!
}

// ✅ Use route handlers instead
// app/api/auth/route.ts
export async function GET(request: Request) {
  // Auth logic here
}
```

## Image Processing

```typescript
// ❌ Sharp not available
import sharp from 'sharp'
const resized = await sharp(buffer).resize(300).toBuffer()

// ✅ Alternative 1: Cloudflare Images (paid)
const imageUrl = `https://i.ytimg.com/vi/l3M86oaxVDA/sddefault.jpg`

// ✅ Alternative 2: Serve originals, use CSS
<img 
  src="/image.jpg"
  style={{ objectFit: 'cover', width: 300, height: 300 }}
/>

// ✅ Alternative 3: Browser-based (client component)
'use client'
import Pica from 'pica'
```

## Environment Variables

```typescript
// ❌ process.env.NODE_ENV unreliable
if (process.env.NODE_ENV === 'production') { }

// ✅ Use Cloudflare's ENVIRONMENT binding
if (env.ENVIRONMENT === 'production') { }

// ✅ Or use NEXT_PUBLIC_ for client-safe vars
if (process.env.NEXT_PUBLIC_ENV === 'production') { }
```

## Cold Starts

Cloudflare Workers use V8 isolates:

- **Cold start**: ~0ms (near-instant)
- **No container overhead**: Unlike Lambda
- **Shared across requests**: Code is cached

## Subrequest Limits

```typescript
// ❌ Too many subrequests (>50)
const promises = urls.map(url => fetch(url)) // 100 URLs
await Promise.all(promises) // Will fail

// ✅ Batch or limit requests
const batched = chunk(urls, 10)
for (const batch of batched) {
  await Promise.all(batch.map(fetch))
}
```

## Compatible Libraries

| Use | Avoid |
|-----|-------|
| `@payloadcms/db-sqlite` | `@payloadcms/db-mongodb` |
| `@payloadcms/storage-r2` | `@payloadcms/plugin-cloud-storage` with S3 |
| `@payloadcms/richtext-lexical` | Libraries requiring Node APIs |
| `bcryptjs` (pure JS) | `bcrypt` (native) |
| `uuid` | Node's `crypto.randomBytes` |

## Debugging

```bash
# Test locally with Workers constraints
pnpm wrangler pages dev .vercel/output/static

# Check logs
pnpm wrangler pages deployment tail

# View real-time logs
pnpm wrangler tail
```

---
*See `troubleshooting/cloudflare-errors` for common issues*