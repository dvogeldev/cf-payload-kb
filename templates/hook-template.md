# Hook Template

> **Skill ID**: `templates/hook`  
> **Tags**: `templates`, `payload`, `hooks`  
> **Difficulty**: Intermediate  
> **Dependencies**: `payload/hooks`

## Description

Boilerplate for Payload CMS hooks.

## Revalidation Hook

```typescript
// collections/Posts/hooks/revalidate.ts
import { revalidateTag } from 'next/cache'
import type { CollectionAfterChangeHook } from 'payload'

export const revalidatePosts: CollectionAfterChangeHook = ({
  doc,
  req: { context },
}) => {
  if (context?.disableRevalidate) return doc
  
  revalidateTag('posts')
  
  return doc
}
```

## Auto-Slug Hook

```typescript
// hooks/autoSlug.ts
import type { CollectionBeforeValidateHook } from 'payload'

function slugify(text: string): string {
  return text
    .toLowerCase()
    .replace(/[^\w\s-]/g, '')
    .replace(/\s+/g, '-')
    .trim()
}

export const autoSlug: CollectionBeforeValidateHook = ({
  data,
  operation,
}) => {
  if (operation === 'create' && data?.title && !data?.slug) {
    data.slug = slugify(data.title)
  }
  return data
}
```

## Populate Timestamp Hook

```typescript
// hooks/populatePublishedAt.ts
import type { CollectionBeforeChangeHook } from 'payload'

export const populatePublishedAt: CollectionBeforeChangeHook = ({
  data,
  operation,
  originalDoc,
}) => {
  if (
    operation === 'update' &&
    data?.status === 'published' &&
    !originalDoc?.publishedAt
  ) {
    data.publishedAt = new Date().toISOString()
  }
  return data
}
```

## Before Delete Hook

```typescript
// hooks/cascadeDelete.ts
import type { CollectionBeforeDeleteHook } from 'payload'

export const cascadeDelete: CollectionBeforeDeleteHook = async ({
  req,
  id,
}) => {
  await req.payload.delete({
    collection: 'comments',
    where: { post: { equals: id } },
    req,
  })
}
```