# PayloadCMS Hooks

> **Skill ID**: `payload/hooks`  
> **Tags**: `payload`, `hooks`, `lifecycle`  
> **Difficulty**: Intermediate  
> **Dependencies**: `core/payload-fundamentals`  
> **Related**: `payload/collections`, `patterns/revalidation`, `troubleshooting/hook-loops`

## Description

Payload lifecycle hooks with transaction safety and Cloudflare-compatible patterns.

## When to Use

- Auto-generating slugs
- Triggering cache revalidation
- Data transformations
- Side effects (notifications, logging)

## Hook Types & Order

```
beforeOperation → beforeValidate → beforeChange → afterChange → afterOperation
                                                → beforeRead → afterRead
                                                → beforeDelete → afterDelete
```

## Critical Rule: Transaction Safety

```typescript
// ❌ DATA CORRUPTION RISK
hooks: {
  afterChange: [
    async ({ doc, req }) => {
      await req.payload.create({
        collection: 'audit-log',
        data: { docId: doc.id },
        // Missing req - separate transaction!
      })
    },
  ],
}

// ✅ ATOMIC - same transaction
hooks: {
  afterChange: [
    async ({ doc, req }) => {
      await req.payload.create({
        collection: 'audit-log',
        data: { docId: doc.id },
        req, // ✅ Maintains atomicity
      })
    },
  ],
}
```

## Prevent Hook Recursion

```typescript
// ❌ INFINITE LOOP
hooks: {
  afterChange: [
    async ({ doc, req }) => {
      await req.payload.update({
        collection: 'posts',
        id: doc.id,
        data: { views: doc.views + 1 },
        req,
      }) // Triggers afterChange again!
    },
  ],
}

// ✅ SAFE - context flag
hooks: {
  afterChange: [
    async ({ doc, req, context }) => {
      if (context?.skipHooks) return doc

      await req.payload.update({
        collection: 'posts',
        id: doc.id,
        data: { views: doc.views + 1 },
        context: { skipHooks: true },
        req,
      })
      return doc
    },
  ],
}
```

## Revalidation Hook (Cloudflare)

```typescript
import { revalidateTag } from 'next/cache'
import type { CollectionAfterChangeHook } from 'payload'

export const revalidateManufacturers: CollectionAfterChangeHook = ({
  doc,
  req: { context },
}) => {
  // Check context to prevent revalidation during seeding
  if (!context?.disableRevalidate) {
    if (doc.featured) {
      revalidateTag('manufacturers-featured')
    }
    revalidateTag('manufacturers')
  }
  return doc
}
```

## Auto-Slug Hook

```typescript
import type { CollectionBeforeValidateHook } from 'payload'
import { slugify } from '@/utilities/slugify'

export const autoSlug: CollectionBeforeValidateHook = async ({
  data,
  operation,
  originalDoc,
}) => {
  if (operation === 'create' || data?.title !== originalDoc?.title) {
    data.slug = slugify(data.title)
  }
  return data
}
```

## Populate Published Date

```typescript
export const populatePublishedAt: CollectionBeforeChangeHook = ({
  data,
  operation,
  originalDoc,
}) => {
  if (operation === 'update' && data.status === 'published' && !originalDoc?.publishedAt) {
    data.publishedAt = new Date()
  }
  return data
}
```

## Media Prefix Hook (R2)

```typescript
export const prefixMedia: CollectionBeforeChangeHook = async ({
  data,
  req,
}) => {
  if (data.manufacturer) {
    const manufacturer = await req.payload.findByID({
      collection: 'manufacturers',
      id: data.manufacturer,
      depth: 0,
    })
    data.prefix = `manufacturers/${manufacturer.slug}/`
  }
  return data
}
```

## Field-Level Hooks

```typescript
{
  name: 'fullName',
  type: 'text',
  hooks: {
    afterRead: [
      ({ siblingData }) => `${siblingData.firstName} ${siblingData.lastName}`,
    ],
  },
}
```

## Hook Arguments Reference

| Hook | Arguments |
|------|----------|
| `beforeValidate` | `data, req, operation, originalDoc` |
| `beforeChange` | `data, req, operation, originalDoc` |
| `afterChange` | `doc, req, operation, previousDoc, context` |
| `afterRead` | `doc, req, query` |
| `beforeDelete` | `req, id` |
| `afterDelete` | `doc, req, id` |

---
*See `troubleshooting/hook-loops` for debugging*