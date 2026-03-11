# PayloadCMS Globals

> **Skill ID**: `payload/globals`  
> **Tags**: `payload`, `globals`, `settings`  
> **Difficulty**: Beginner  
> **Dependencies**: `core/payload-fundamentals`  
> **Related**: `payload/hooks`, `payload/access-control`

## Description

Payload Globals for site-wide settings and singleton content.

## When to Use

- Site settings (logo, social links)
- Navigation menus
- Footer content
- SEO defaults

## Basic Global

```typescript
import type { GlobalConfig } from 'payload'

export const Settings: GlobalConfig = {
  slug: 'settings',
  admin: {
    group: 'Admin',
  },
  access: {
    read: () => true,
    update: ({ req: { user } }) => user?.roles?.includes('admin'),
  },
  fields: [
    {
      name: 'siteName',
      type: 'text',
      required: true,
    },
    {
      name: 'logo',
      type: 'upload',
      relationTo: 'media',
    },
    {
      name: 'socialLinks',
      type: 'array',
      fields: [
        { name: 'platform', type: 'select', options: ['twitter', 'linkedin', 'github'] },
        { name: 'url', type: 'text' },
      ],
    },
  ],
}
```

## Navigation Global

```typescript
export const MainNav: GlobalConfig = {
  slug: 'main-nav',
  admin: {
    group: 'Navigation',
  },
  fields: [
    {
      name: 'items',
      type: 'array',
      maxRows: 8,
      fields: [
        { name: 'label', type: 'text', required: true },
        { name: 'link', type: 'relationship', relationTo: 'pages' },
        {
          name: 'children',
          type: 'array',
          maxRows: 6,
          fields: [
            { name: 'label', type: 'text', required: true },
            { name: 'link', type: 'relationship', relationTo: 'pages' },
          ],
        },
      ],
    },
  ],
  hooks: {
    afterChange: [
      async ({ req: { context } }) => {
        if (!context?.disableRevalidate) {
          revalidateTag('main-nav')
        }
      },
    ],
  },
}
```

## Footer Global

```typescript
export const Footer: GlobalConfig = {
  slug: 'footer',
  fields: [
    {
      name: 'columns',
      type: 'array',
      maxRows: 4,
      fields: [
        { name: 'title', type: 'text' },
        {
          name: 'links',
          type: 'array',
          fields: [
            { name: 'label', type: 'text' },
            { name: 'url', type: 'text' },
          ],
        },
      ],
    },
    { name: 'copyright', type: 'text' },
  ],
}
```

## Fetching Globals

```typescript
import { getPayload } from 'payload'
import config from '@payload-config'
import { unstable_cache } from 'next/cache'

// Cached fetch
export const getSettings = unstable_cache(
  async () => {
    const payload = await getPayload({ config })
    return payload.findGlobal({ slug: 'settings' })
  },
  ['settings'],
  { tags: ['settings'] }
)

// In Server Component
export default async function Layout({ children }) {
  const settings = await getSettings()
  return (
    <html>
      <body>
        <header>{settings.siteName}</header>
        {children}
      </body>
    </html>
  )
}
```

## Globals with Versions

```typescript
export const Homepage: GlobalConfig = {
  slug: 'homepage',
  versions: {
    drafts: true,
    max: 10,
  },
  fields: [
    { name: 'heroTitle', type: 'text' },
    { name: 'heroContent', type: 'richText' },
  ],
}
```

## Config Registration

```typescript
// payload.config.ts
import { Settings } from './globals/Settings'
import { MainNav } from './globals/MainNav'
import { Footer } from './globals/Footer'

export default buildConfig({
  globals: [Settings, MainNav, Footer],
  // ...
})
```

---
*See `nextjs/caching` for cache strategies*