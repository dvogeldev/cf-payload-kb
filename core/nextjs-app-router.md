# Next.js App Router Essentials

> **Skill ID**: `core/nextjs-app-router`  
> **Tags**: `nextjs`, `core`, `essential`  
> **Difficulty**: Beginner  
> **Dependencies**: None  
> **Related**: `nextjs/server-components`, `nextjs/server-actions`, `nextjs/caching`

## Description

Next.js 14/15 App Router patterns optimized for Cloudflare Pages deployment.

## When to Use

- Building frontend routes for Payload CMS
- Understanding server vs client components
- Implementing data fetching strategies

## Directory Structure

```
app/
├── (frontend)/           # Route group (no URL segment)
│   ├── layout.tsx       # Shared layout
│   ├── page.tsx         # Home page
│   ├── [slug]/
│   │   └── page.tsx     # Dynamic pages
│   └── blog/
│       └── [...slug]/
│           └── page.tsx # Catch-all
├── (payload)/            # Admin panel (protected)
│   └── admin/
├── api/                  # API routes
└── layout.tsx            # Root layout
```

## Server Components (Default)

```tsx
// app/(frontend)/page.tsx
import { getPayload } from 'payload'
import config from '@payload-config'

export default async function HomePage() {
  const payload = await getPayload({ config })
  const { docs } = await payload.find({ collection: 'pages' })
  
  return (
    <main>
      {docs.map(page => (
        <article key={page.id}>
          <h1>{page.title}</h1>
        </article>
      ))}
    </main>
  )
}
```

## Client Components

```tsx
'use client'

import { useState } from 'react'

export function Counter() {
  const [count, setCount] = useState(0)
  return <button onClick={() => setCount(c => c + 1)}>{count}</button>
}
```

## Dynamic Routes

```tsx
// app/(frontend)/[slug]/page.tsx
import { getPayload } from 'payload'
import config from '@payload-config'
import { notFound } from 'next/navigation'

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
  
  return <h1>{page.title}</h1>
}

// Generate static params
export async function generateStaticParams() {
  const payload = await getPayload({ config })
  const { docs } = await payload.find({ collection: 'pages', limit: 1000 })
  return docs.map(doc => ({ slug: doc.slug }))
}
```

## Metadata

```tsx
import type { Metadata } from 'next'

export const metadata: Metadata = {
  title: 'My Site',
  description: 'Built with Payload + Cloudflare',
}

// Or dynamic
export async function generateMetadata({ params }: Props): Promise<Metadata> {
  const { slug } = await params
  const page = await getPage(slug)
  return { title: page.title }
}
```

## Route Handlers (API)

```typescript
// app/api/revalidate/route.ts
import { revalidateTag } from 'next/cache'

export async function POST(request: Request) {
  const { tag, secret } = await request.json()
  
  if (secret !== process.env.REVALIDATION_SECRET) {
    return Response.json({ error: 'Invalid secret' }, { status: 401 })
  }
  
  revalidateTag(tag)
  return Response.json({ revalidated: true })
}
```

## Loading & Error States

```tsx
// app/(frontend)/loading.tsx
export default function Loading() {
  return <div>Loading...</div>
}

// app/(frontend)/error.tsx
'use client'
export default function Error({ error, reset }) {
  return (
    <div>
      <h2>Something went wrong!</h2>
      <button onClick={reset}>Try again</button>
    </div>
  )
}
```

---
*See `nextjs/caching` for cache strategies on Cloudflare*