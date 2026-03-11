# Collection Template

> **Skill ID**: `templates/collection`  
> **Tags**: `templates`, `payload`, `collection`  
> **Difficulty**: Beginner  
> **Dependencies**: `payload/collections`

## Description

Boilerplate for creating new Payload CMS collections.

## Basic Collection

```typescript
// collections/Posts/index.ts
import type { CollectionConfig } from 'payload'

export const Posts: CollectionConfig = {
  slug: 'posts',
  admin: {
    useAsTitle: 'title',
    defaultColumns: ['title', 'status', 'createdAt'],
    group: 'Content',
  },
  access: {
    read: () => true,
    create: ({ req }) => !!req.user,
    update: ({ req }) => !!req.user,
    delete: ({ req }) => req.user?.roles?.includes('admin'),
  },
  fields: [
    {
      name: 'title',
      type: 'text',
      required: true,
    },
    {
      name: 'slug',
      type: 'text',
      unique: true,
      index: true,
      admin: {
        position: 'sidebar',
      },
    },
    {
      name: 'content',
      type: 'richText',
    },
    {
      name: 'status',
      type: 'select',
      options: [
        { label: 'Draft', value: 'draft' },
        { label: 'Published', value: 'published' },
      ],
      defaultValue: 'draft',
      admin: {
        position: 'sidebar',
      },
    },
  ],
  hooks: {
    afterChange: [
      // Add revalidation hook
    ],
  },
  timestamps: true,
}
```

## Collection with Versions

```typescript
export const Pages: CollectionConfig = {
  slug: 'pages',
  versions: {
    drafts: {
      autosave: true,
      validate: false,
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
    // ...
  ],
}
```

## Directory Structure

```
collections/
└── Posts/
    ├── index.ts       # Collection config
    └── hooks/
        └── revalidate.ts
```