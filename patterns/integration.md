# Integration Patterns

> **Skill ID**: `patterns/integration`  
> **Tags**: `patterns`, `integration`, `payload`, `cloudflare`, `nextjs`  
> **Difficulty**: Advanced  
> **Dependencies**: `core/payload-fundamentals`, `core/cloudflare-essentials`  
> **Related**: `patterns/revalidation`, `payload/hooks`

## Description

Patterns for integrating Payload CMS with Cloudflare and Next.js.

## When to Use

- Setting up new projects
- Connecting all stack components
- Understanding data flow

## Architecture Overview

```
┌─────────────────────────────────────────────┐
│              Cloudflare CDN                    │
│         (Static + Edge Caching)                │
└──────────────────────┬──────────────────────┘
                       │
        ┌──────────────┼──────────────┐
        │              │              │
┌───────┴──────┐ ┌────┴──────┐ ┌───┴────────┐
│   Next.js    │ │  Payload  │ │   API      │
│  Frontend   │ │   Admin   │ │  Routes    │
└──────┬───────┘ └────┬──────┘ └────┬─────────┘
       │              │              │
       └──────────────┼──────────────┘
                      │
        ┌─────────────┼─────────────┐
        │             │             │
  ┌─────┴─────┐ ┌────┴─────┐ ┌────┴──────┐
  │     D1    │ │    R2    │ │    KV     │
  │ (SQLite) │ │ (Files)  │ │ (Cache)   │
  └───────────┘ └──────────┘ └───────────┘
```

## Data Flow: Content Creation

```
1. Editor creates/updates in Payload Admin
2. Payload validates & saves to D1
3. afterChange hook triggers revalidateTag()
4. Next.js cache is invalidated
5. Next request fetches fresh data
6. Cloudflare CDN caches new response
```

## Data Flow: Media Upload

```
1. Editor uploads file in Admin
2. Payload processes upload
3. R2 adapter stores file in bucket
4. Database stores metadata + R2 key
5. CDN serves file from R2 public URL
```

## Full Stack Config

```typescript
// payload.config.ts
import { buildConfig } from 'payload'
import { sqliteAdapter } from '@payloadcms/db-sqlite'
import { r2Storage } from '@payloadcms/storage-r2'
import { lexicalEditor } from '@payloadcms/richtext-lexical'

export default buildConfig({
  // Database
  db: sqliteAdapter({
    client: { url: process.env.DATABASE_URL },
    idType: 'uuid',
  }),
  
  // Editor
  editor: lexicalEditor(),
  
  // Storage
  plugins: [
    r2Storage({
      collections: { media: { prefix: 'media' } },
      bucket: process.env.R2_BUCKET,
      config: {
        endpoint: process.env.R2_ENDPOINT,
        accessKeyId: process.env.R2_ACCESS_KEY_ID,
        secretAccessKey: process.env.R2_SECRET_ACCESS_KEY,
        region: 'auto',
      },
    }),
  ],
  
  // Collections with revalidation hooks
  collections: [Users, Media, Pages, Posts, Manufacturers],
  globals: [Settings, MainNav, Footer],
})
```

## Reusable Data Fetching

```typescript
// lib/payload.ts
import { getPayload } from 'payload'
import config from '@payload-config'
import { unstable_cache } from 'next/cache'
import { CACHE_TAGS } from './cache-tags'

let payloadInstance: ReturnType<typeof getPayload> | null = null

export async function getPayloadInstance() {
  if (!payloadInstance) {
    payloadInstance = getPayload({ config })
  }
  return payloadInstance
}

export const getPages = unstable_cache(
  async () => {
    const payload = await getPayloadInstance()
    return payload.find({
      collection: 'pages',
      where: { _status: { equals: 'published' } },
    })
  },
  ['pages'],
  { tags: [CACHE_TAGS.pages] }
)

export const getSettings = unstable_cache(
  async () => {
    const payload = await getPayloadInstance()
    return payload.findGlobal({ slug: 'settings' })
  },
  ['settings'],
  { tags: [CACHE_TAGS.settings] }
)
```

## Environment Variables

```bash
# .env.local

# Payload
PAYLOAD_SECRET=your-secret-key
DATABASE_URL=file:./data.db  # Local dev

# R2 Storage
R2_BUCKET=your-bucket
R2_ENDPOINT=https://xxx.r2.cloudflarestorage.com
R2_ACCESS_KEY_ID=xxx
R2_SECRET_ACCESS_KEY=xxx

# Revalidation
REVALIDATION_SECRET=your-revalidation-secret

# Public
NEXT_PUBLIC_CDN_URL=https://cdn.yourdomain.com
NEXT_PUBLIC_SITE_URL=https://yourdomain.com
```

## Recommended Scripts

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint",
    "typecheck": "tsc --noEmit",
    "generate:types": "payload generate:types",
    "generate:importmap": "payload generate:importmap",
    "db:migrate": "payload migrate",
    "deploy": "wrangler pages deploy"
  }
}
```

---
*See specific modules for detailed implementation*