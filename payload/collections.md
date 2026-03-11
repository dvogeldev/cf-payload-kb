# PayloadCMS Collections

> **Skill ID**: `payload/collections`  
> **Tags**: `payload`, `collections`, `schema`  
> **Difficulty**: Intermediate  
> **Dependencies**: `core/payload-fundamentals`  
> **Related**: `payload/hooks`, `payload/access-control`, `cloudflare/d1-database`

## Description

Defining and configuring Payload collections with Cloudflare-compatible patterns.

## When to Use

- Creating new content types
- Migrating from MongoDB to D1
- Setting up upload collections

## Basic Collection

```typescript
import type { CollectionConfig } from 'payload'

export const Posts: CollectionConfig = {
  slug: 'posts',
  admin: {
    useAsTitle: 'title',
    defaultColumns: ['title', 'author', 'status', 'createdAt'],
  },
  fields: [
    { name: 'title', type: 'text', required: true },
    { name: 'slug', type: 'text', unique: true, index: true },
    { name: 'content', type: 'richText' },
    { name: 'author', type: 'relationship', relationTo: 'users' },
    { name: 'status', type: 'select', options: ['draft', 'published'] },
  ],
  timestamps: true,
}
```

## Auth Collection (RBAC)

```typescript
export const Users: CollectionConfig = {
  slug: 'users',
  auth: true,
  fields: [
    {
      name: 'roles',
      type: 'select',
      hasMany: true,
      options: ['admin', 'editor', 'user'],
      defaultValue: ['user'],
      required: true,
      saveToJWT: true, // ✅ Fast access checks
      access: {
        update: ({ req: { user } }) => user?.roles?.includes('admin'),
      },
    },
  ],
}
```

## Media Collection (R2)

```typescript
export const Media: CollectionConfig = {
  slug: 'media',
  upload: {
    staticDir: 'media', // Local dev only
    mimeTypes: ['image/*', 'video/*', 'application/pdf'],
    // No imageSizes - sharp not available
  },
  admin: {
    useAsTitle: 'filename',
  },
  fields: [
    { name: 'alt', type: 'text' },
    {
      name: 'prefix',
      type: 'text',
      admin: { readOnly: true },
    },
  ],
  folders: true, // Enable folders
  hooks: {
    beforeChange: [
      // See payload/hooks for prefix logic
    ],
  },
}
```

## Collection with Versions

```typescript
export const Pages: CollectionConfig = {
  slug: 'pages',
  versions: {
    drafts: {
      autosave: true,
      validate: false, // Don't validate drafts
    },
    maxPerDoc: 25,
  },
  access: {
    read: ({ req: { user } }) => {
      if (!user) return { _status: { equals: 'published' } }
      return true
    },
  },
  fields: [
    { name: 'title', type: 'text', required: true },
    { name: 'slug', type: 'text', unique: true },
    { name: 'content', type: 'richText' },
  ],
}
```

## Auto-Increment Pattern (D1)

```typescript
// For company_id, territory_id, etc.
export const Manufacturers: CollectionConfig = {
  slug: 'manufacturers',
  fields: [
    {
      name: 'company_id',
      type: 'number',
      unique: true,
      admin: { readOnly: true },
    },
    { name: 'name', type: 'text', required: true },
  ],
  hooks: {
    beforeChange: [
      async ({ data, operation, req }) => {
        if (operation === 'create') {
          const { docs } = await req.payload.find({
            collection: 'manufacturers',
            sort: '-company_id',
            limit: 1,
          })
          data.company_id = (docs[0]?.company_id ?? 0) + 1
        }
        return data
      },
    ],
  },
}
```

## Directory Structure

```
collections/
├── Manufacturers/
│   ├── index.ts           # Collection config
│   └── hooks/
│       └── revalidateManufacturers.ts
├── Media/
│   ├── index.ts
│   └── hooks/
│       └── prefixMedia.ts
└── index.ts               # Export all
```

## D1 Constraints

- ❌ No `point` field type
- ❌ Limited transaction support
- ✅ Use `idType: 'uuid'`
- ✅ Simple relationships work well
- ⚠️ Avoid deeply nested writes

---
*See `payload/hooks` for collection hooks*