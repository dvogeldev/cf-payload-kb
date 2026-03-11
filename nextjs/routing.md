# Next.js Routing Patterns

> **Skill ID**: `nextjs/routing`  
> **Tags**: `nextjs`, `routing`, `app-router`  
> **Difficulty**: Intermediate  
> **Dependencies**: `core/nextjs-app-router`  
> **Related**: `nextjs/server-components`, `payload/collections`

## Description

Next.js App Router patterns for Payload CMS-driven sites.

## When to Use

- Setting up dynamic routes
- Creating catch-all routes
- Organizing route groups

## Directory Structure

```
app/
├── (frontend)/           # Route group (no URL segment)
│   ├── layout.tsx       # Frontend layout
│   ├── page.tsx         # / (home)
│   ├── [slug]/
│   │   └── page.tsx     # /about, /contact, etc.
│   ├── blog/
│   │   ├── page.tsx     # /blog
│   │   └── [slug]/
│   │       └── page.tsx # /blog/my-post
│   └── [...path]/
│       └── page.tsx     # Catch-all fallback
├── (payload)/            # Admin routes
│   └── admin/
│       └── [[...segments]]/
│           └── page.tsx
└── api/                  # API routes
    ├── revalidate/
    │   └── route.ts
    └── [...slug]/
        └── route.ts      # Payload API
```

## Dynamic Route

```tsx
// app/(frontend)/[slug]/page.tsx
import { getPayload } from 'payload'
import config from '@payload-config'
import { notFound } from 'next/navigation'
import type { Metadata } from 'next'

type Props = {
  params: Promise<{ slug: string }>
}

export default async function Page({ params }: Props) {
  const { slug } = await params
  const payload = await getPayload({ config })
  
  const { docs } = await payload.find({
    collection: 'pages',
    where: { slug: { equals: slug } },
    limit: 1,
  })
  
  const page = docs[0]
  if (!page) notFound()
  
  return (
    <main>
      <h1>{page.title}</h1>
    </main>
  )
}

export async function generateStaticParams() {
  const payload = await getPayload({ config })
  const { docs } = await payload.find({
    collection: 'pages',
    select: { slug: true },
    limit: 1000,
  })
  return docs.map(doc => ({ slug: doc.slug }))
}

export async function generateMetadata({ params }: Props): Promise<Metadata> {
  const { slug } = await params
  // Fetch and return metadata
  return { title: slug }
}
```

## Nested Dynamic Routes

```tsx
// app/(frontend)/manufacturers/[slug]/page.tsx
type Props = {
  params: Promise<{ slug: string }>
}

export default async function ManufacturerPage({ params }: Props) {
  const { slug } = await params
  // Fetch manufacturer by slug
}

// app/(frontend)/manufacturers/[slug]/products/[productSlug]/page.tsx
type ProductProps = {
  params: Promise<{ slug: string; productSlug: string }>
}

export default async function ProductPage({ params }: ProductProps) {
  const { slug, productSlug } = await params
  // Fetch product
}
```

## Catch-All Route

```tsx
// app/(frontend)/[...path]/page.tsx
// Matches /any/nested/path

type Props = {
  params: Promise<{ path: string[] }>
}

export default async function CatchAllPage({ params }: Props) {
  const { path } = await params
  const fullPath = path.join('/')
  
  // Try to find page by full path
  const page = await getPageByPath(fullPath)
  if (!page) notFound()
  
  return <h1>{page.title}</h1>
}
```

## Optional Catch-All

```tsx
// app/(payload)/admin/[[...segments]]/page.tsx
// Matches /admin, /admin/collections, /admin/collections/posts, etc.

export default function AdminPage() {
  // Payload handles this
}
```

## Route Groups

```
app/
├── (marketing)/        # Marketing pages
│   ├── layout.tsx     # Marketing layout
│   ├── page.tsx       # /
│   └── about/
├── (shop)/             # E-commerce pages
│   ├── layout.tsx     # Shop layout
│   ├── products/
│   └── cart/
└── (auth)/             # Auth pages
    ├── layout.tsx     # Minimal layout
    ├── login/
    └── register/
```

## Parallel Routes

```
app/
├── @modal/            # Parallel route
│   └── login/
│       └── page.tsx
├── layout.tsx        # Receives modal prop
└── page.tsx
```

```tsx
// app/layout.tsx
export default function Layout({
  children,
  modal,
}: {
  children: React.ReactNode
  modal: React.ReactNode
}) {
  return (
    <html>
      <body>
        {children}
        {modal}
      </body>
    </html>
  )
}
```

## API Routes

```typescript
// app/api/posts/route.ts
import { NextResponse } from 'next/server'
import { getPayload } from 'payload'
import config from '@payload-config'

export async function GET(request: Request) {
  const { searchParams } = new URL(request.url)
  const limit = parseInt(searchParams.get('limit') || '10')
  
  const payload = await getPayload({ config })
  const posts = await payload.find({
    collection: 'posts',
    limit,
  })
  
  return NextResponse.json(posts)
}

export async function POST(request: Request) {
  const data = await request.json()
  // Handle POST
}
```

## Sitemap

```typescript
// app/sitemap.ts
import { MetadataRoute } from 'next'
import { getPayload } from 'payload'
import config from '@payload-config'

export default async function sitemap(): Promise<MetadataRoute.Sitemap> {
  const payload = await getPayload({ config })
  
  const { docs: pages } = await payload.find({
    collection: 'pages',
    where: { _status: { equals: 'published' } },
    limit: 1000,
  })
  
  return pages.map(page => ({
    url: `https://example.com/${page.slug}`,
    lastModified: page.updatedAt,
    changeFrequency: 'weekly',
    priority: page.slug === 'home' ? 1 : 0.8,
  }))
}
```

---
*See `nextjs/server-components` for data fetching*