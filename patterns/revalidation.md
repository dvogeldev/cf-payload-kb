# Revalidation Patterns

> **Skill ID**: `patterns/revalidation`  
> **Tags**: `patterns`, `caching`, `revalidation`, `cloudflare`  
> **Difficulty**: Advanced  
> **Dependencies**: `nextjs/caching`, `payload/hooks`  
> **Related**: `nextjs/server-actions`, `cloudflare/workers-constraints`

## Description

Comprehensive revalidation strategies for Payload + Cloudflare deployments.

## When to Use

- Setting up cache invalidation
- Coordinating content updates
- Debugging stale content issues

## 🚨 Golden Rule

```typescript
// ❌ NEVER use ISR seconds on Cloudflare
export const revalidate = 60

// ✅ ALWAYS use on-demand revalidation
import { revalidateTag, revalidatePath } from 'next/cache'
```

## Tag Strategy

```typescript
// lib/cache-tags.ts
export const CACHE_TAGS = {
  // Collection-level
  pages: 'pages',
  posts: 'posts',
  manufacturers: 'manufacturers',
  videos: 'videos',
  promotions: 'promotions',
  
  // Filtered views
  manufacturersFeatured: 'manufacturers-featured',
  postsPublished: 'posts-published',
  
  // Globals
  mainNav: 'main-nav',
  footer: 'footer',
  settings: 'settings',
  
  // Special
  sitemap: 'pages-sitemap',
} as const
```

## Hook Pattern

```typescript
// collections/Manufacturers/hooks/revalidate.ts
import { revalidateTag } from 'next/cache'
import type { CollectionAfterChangeHook } from 'payload'
import { CACHE_TAGS } from '@/lib/cache-tags'

export const revalidateManufacturers: CollectionAfterChangeHook = ({
  doc,
  previousDoc,
  req: { context },
}) => {
  // Skip during bulk operations
  if (context?.disableRevalidate) return doc
  
  // Always revalidate collection
  revalidateTag(CACHE_TAGS.manufacturers)
  
  // Conditional revalidation
  if (doc.featured || previousDoc?.featured) {
    revalidateTag(CACHE_TAGS.manufacturersFeatured)
  }
  
  // Path-based revalidation
  if (doc.slug) {
    revalidatePath(`/manufacturers/${doc.slug}`)
  }
  
  return doc
}
```

## Bulk Operation Context

```typescript
// During seeding or migrations, disable revalidation
await payload.create({
  collection: 'posts',
  data: postData,
  context: { disableRevalidate: true }, // ✅ Prevents hook revalidation
  req,
})

// After bulk operation, revalidate once
revalidateTag('posts')
```

## API Endpoint

```typescript
// app/api/revalidate/route.ts
import { revalidateTag, revalidatePath } from 'next/cache'
import { NextResponse } from 'next/server'

export async function POST(request: Request) {
  try {
    const { secret, tag, path } = await request.json()
    
    // Verify secret
    if (secret !== process.env.REVALIDATION_SECRET) {
      return NextResponse.json(
        { error: 'Invalid secret' },
        { status: 401 }
      )
    }
    
    // Revalidate by tag or path
    if (tag) {
      revalidateTag(tag)
      return NextResponse.json({ revalidated: true, tag })
    }
    
    if (path) {
      revalidatePath(path)
      return NextResponse.json({ revalidated: true, path })
    }
    
    return NextResponse.json(
      { error: 'Tag or path required' },
      { status: 400 }
    )
  } catch (error) {
    return NextResponse.json(
      { error: 'Invalid request' },
      { status: 400 }
    )
  }
}
```

## Client-Side Trigger

```typescript
// From admin panel or external service
async function triggerRevalidation(tag: string) {
  const response = await fetch('/api/revalidate', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      secret: process.env.REVALIDATION_SECRET,
      tag,
    }),
  })
  return response.json()
}
```

## Server Action

```typescript
// app/actions.ts
'use server'

import { revalidateTag } from 'next/cache'
import { CACHE_TAGS } from '@/lib/cache-tags'

export async function clearCache(tags: string[]) {
  for (const tag of tags) {
    revalidateTag(tag)
  }
  return { revalidated: tags }
}

export async function clearAllCache() {
  Object.values(CACHE_TAGS).forEach(tag => revalidateTag(tag))
  return { revalidated: 'all' }
}
```

## Debugging Checklist

1. ✅ Hook has `!context?.disableRevalidate` check
2. ✅ Correct tag name used
3. ✅ `revalidateTag` imported from `next/cache`
4. ✅ `unstable_cache` has matching tags
5. ✅ No `revalidate: N` in page exports
6. ✅ Cloudflare cache purged if needed

---
*See `troubleshooting/cache-issues` for debugging*