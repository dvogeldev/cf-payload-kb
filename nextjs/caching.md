# Next.js Caching on Cloudflare

> **Skill ID**: `nextjs/caching`  
> **Tags**: `nextjs`, `caching`, `cloudflare`, `performance`  
> **Difficulty**: Advanced  
> **Dependencies**: `core/nextjs-app-router`, `core/cloudflare-essentials`  
> **Related**: `patterns/revalidation`, `payload/hooks`

## Description

Caching strategies for Next.js + Payload on Cloudflare (no ISR `revalidate` seconds).

## When to Use

- Optimizing page load times
- Setting up on-demand revalidation
- Understanding Cloudflare's cache behavior

## 🚨 Critical Rule: No ISR Seconds

```typescript
// ❌ NOT compatible with Cloudflare
export const revalidate = 60 // ISR seconds - AVOID!

// ✅ Use on-demand revalidation
export const revalidate = false // Static until revalidated
// or omit entirely
```

## unstable_cache Pattern

```typescript
import { unstable_cache } from 'next/cache'
import { getPayload } from 'payload'
import config from '@payload-config'

export const getPages = unstable_cache(
  async () => {
    const payload = await getPayload({ config })
    const { docs } = await payload.find({
      collection: 'pages',
      where: { _status: { equals: 'published' } },
    })
    return docs
  },
  ['pages-list'], // Cache key
  {
    tags: ['pages'], // Revalidation tags
    revalidate: false, // Never expire (on-demand only)
  }
)

export const getPageBySlug = unstable_cache(
  async (slug: string) => {
    const payload = await getPayload({ config })
    const { docs } = await payload.find({
      collection: 'pages',
      where: { slug: { equals: slug } },
      limit: 1,
    })
    return docs[0] || null
  },
  ['page-by-slug'],
  { tags: ['pages'] }
)
```

## Revalidation Tags

```typescript
// Common tags used in Payload projects
const CACHE_TAGS = {
  pages: 'pages',
  pagesSitemap: 'pages-sitemap',
  posts: 'posts',
  manufacturers: 'manufacturers',
  manufacturersFeatured: 'manufacturers-featured',
  videos: 'videos',
  promotions: 'promotions',
  mainNav: 'main-nav',
  footer: 'footer',
  settings: 'settings',
}
```

## Revalidation in Hooks

```typescript
// collections/Pages/hooks/revalidatePages.ts
import { revalidateTag } from 'next/cache'
import type { CollectionAfterChangeHook } from 'payload'

export const revalidatePages: CollectionAfterChangeHook = ({
  doc,
  req: { context },
}) => {
  // Skip during seeding/bulk operations
  if (context?.disableRevalidate) return doc
  
  revalidateTag('pages')
  revalidateTag('pages-sitemap')
  
  // Revalidate specific page path
  if (doc.slug) {
    revalidatePath(`/${doc.slug}`)
  }
  
  return doc
}
```

## Manual Revalidation Endpoint

```typescript
// app/api/revalidate/route.ts
import { revalidateTag } from 'next/cache'
import { NextResponse } from 'next/server'

export async function POST(request: Request) {
  const { secret, tag } = await request.json()
  
  if (secret !== process.env.REVALIDATION_SECRET) {
    return NextResponse.json({ error: 'Invalid secret' }, { status: 401 })
  }
  
  if (!tag) {
    return NextResponse.json({ error: 'Tag required' }, { status: 400 })
  }
  
  revalidateTag(tag)
  
  return NextResponse.json({ revalidated: true, tag })
}
```

## fetch() Caching

```typescript
// Cached by default
const data = await fetch('https://api.example.com/data')

// With explicit cache control
const data = await fetch('https://api.example.com/data', {
  next: {
    tags: ['external-api'],
    revalidate: false, // On-demand only
  }
})

// No cache
const data = await fetch('https://api.example.com/data', {
  cache: 'no-store'
})
```

## generateStaticParams

```typescript
// app/(frontend)/[slug]/page.tsx
import { getPayload } from 'payload'
import config from '@payload-config'

export async function generateStaticParams() {
  const payload = await getPayload({ config })
  const { docs } = await payload.find({
    collection: 'pages',
    where: { _status: { equals: 'published' } },
    select: { slug: true },
    limit: 1000,
  })
  
  return docs.map(doc => ({ slug: doc.slug }))
}

// Allow dynamic paths not in generateStaticParams
export const dynamicParams = true
```

## Cache Headers (Cloudflare)

```typescript
// Set cache headers for static assets
export async function GET() {
  return new Response(data, {
    headers: {
      'Cache-Control': 'public, max-age=31536000, immutable',
      'CDN-Cache-Control': 'max-age=31536000',
    }
  })
}
```

## Debugging Cache

```typescript
// Add cache status headers in development
const response = new Response(data)
response.headers.set('X-Cache-Status', 'HIT')
response.headers.set('X-Cache-Tags', 'pages,posts')
```

```bash
# Check Cloudflare cache status
curl -I https://yoursite.com/page | grep cf-cache-status
```

---
*See `patterns/revalidation` for comprehensive strategies*