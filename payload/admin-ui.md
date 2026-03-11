# PayloadCMS Admin UI Customization

> **Skill ID**: `payload/admin-ui`  
> **Tags**: `payload`, `admin`, `components`, `ui`  
> **Difficulty**: Advanced  
> **Dependencies**: `core/payload-fundamentals`, `core/nextjs-app-router`  
> **Related**: `payload/collections`, `nextjs/server-components`

## Description

Customizing the Payload Admin Panel with custom React components.

## When to Use

- Custom branding (logo, colors)
- Custom dashboard widgets
- Custom field components
- Adding actions to the header

## Component Path Rules

- Paths relative to project root or `config.admin.importMap.baseDir`
- Named exports: `#ExportName` suffix
- Default exports: no suffix needed
- Regenerate import map after changes: `payload generate:importmap`

## Global Admin Components

```typescript
// payload.config.ts
export default buildConfig({
  admin: {
    components: {
      // Branding
      graphics: {
        Logo: '/components/admin/Logo',
        Icon: '/components/admin/Icon',
      },
      
      // Navigation
      Nav: '/components/admin/CustomNav',
      beforeNavLinks: ['/components/admin/NavHeader'],
      afterNavLinks: ['/components/admin/NavFooter'],
      
      // Header
      header: ['/components/admin/AnnouncementBanner'],
      actions: ['/components/admin/ClearCache', '/components/admin/Preview'],
      
      // Dashboard
      beforeDashboard: ['/components/admin/WelcomeMessage'],
      afterDashboard: ['/components/admin/Analytics'],
    },
  },
})
```

## Server Component (Default)

```tsx
// components/admin/WelcomeMessage.tsx
import type { Payload } from 'payload'

interface Props {
  payload: Payload
}

export default async function WelcomeMessage({ payload }: Props) {
  const { totalDocs } = await payload.count({ collection: 'posts' })
  
  return (
    <div className="welcome-banner">
      <h2>Welcome! You have {totalDocs} posts.</h2>
    </div>
  )
}
```

## Client Component

```tsx
// components/admin/ClearCache.tsx
'use client'

import { useState } from 'react'
import { useAuth } from '@payloadcms/ui'

export function ClearCache() {
  const [loading, setLoading] = useState(false)
  const { user } = useAuth()

  const handleClear = async () => {
    setLoading(true)
    await fetch('/api/revalidate', { method: 'POST' })
    setLoading(false)
  }

  if (!user?.roles?.includes('admin')) return null

  return (
    <button onClick={handleClear} disabled={loading}>
      {loading ? 'Clearing...' : 'Clear Cache'}
    </button>
  )
}
```

## Custom Field Component

```typescript
// In collection config
{
  name: 'status',
  type: 'select',
  options: ['draft', 'published', 'archived'],
  admin: {
    components: {
      Field: '/components/fields/StatusField',
      Cell: '/components/fields/StatusCell',
    },
  },
}
```

```tsx
// components/fields/StatusCell.tsx
'use client'

import type { DefaultCellComponentProps } from 'payload'

export const StatusCell: React.FC<DefaultCellComponentProps> = ({ cellData }) => {
  const colors = {
    draft: 'gray',
    published: 'green',
    archived: 'red',
  }
  
  return (
    <span style={{ color: colors[cellData] || 'black' }}>
      {cellData}
    </span>
  )
}
```

## Collection-Level Components

```typescript
export const Posts: CollectionConfig = {
  slug: 'posts',
  admin: {
    components: {
      edit: {
        PreviewButton: '/components/posts/PreviewButton',
        SaveButton: '/components/posts/CustomSave',
      },
      list: {
        Header: '/components/posts/ListHeader',
        beforeList: ['/components/posts/BulkActions'],
      },
    },
  },
}
```

## Useful Hooks (Client Only)

```tsx
'use client'

import {
  useAuth,          // Current user
  useConfig,        // Payload config
  useDocumentInfo,  // Document id, collection
  useField,         // Field value
  useForm,          // Form state
  useLocale,        // Current locale
  useTranslation,   // i18n
} from '@payloadcms/ui'
```

## Styling

```scss
// Use Payload CSS variables
.my-component {
  background-color: var(--theme-elevation-500);
  color: var(--theme-text);
  padding: var(--base);
  border-radius: var(--border-radius-m);
}
```

## Performance Tips

1. Prefer Server Components (no `'use client'`)
2. Use `useFormFields` over `useForm` for specific fields
3. Minimize props serialized to client
4. Import from `@payloadcms/ui` in admin, `@payloadcms/ui/elements/X` in frontend

---
*See `nextjs/server-components` for component patterns*