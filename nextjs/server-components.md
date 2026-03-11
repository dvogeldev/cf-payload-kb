# Next.js Server Components

> **Skill ID**: `nextjs/server-components`  
> **Tags**: `nextjs`, `rsc`, `server-components`  
> **Difficulty**: Intermediate  
> **Dependencies**: `core/nextjs-app-router`  
> **Related**: `nextjs/server-actions`, `payload/collections`

## Description

Server Component patterns for Payload CMS data fetching on Cloudflare.

## When to Use

- Fetching data from Payload
- Rendering pages with CMS content
- SEO-critical pages

## Basic Pattern

```tsx
// app/(frontend)/page.tsx
import { getPayload } from 'payload'
import config from '@payload-config'

export default async function HomePage() {
  const payload = await getPayload({ config })
  
  const { docs: pages } = await payload.find({
    collection: 'pages',
    where: { slug: { equals: 'home' } },
    limit: 1,
  })
  
  const page = pages[0]
  if (!page) return <div>Page not found</div>
  
  return (
    <main>
      <h1>{page.title}</h1>
      {/* Render content */}
    </main>
  )
}
```

## With Caching

```tsx
import { unstable_cache } from 'next/cache'
import { getPayload } from 'payload'
import config from '@payload-config'

const getPage = unstable_cache(
  async (slug: string) => {
    const payload = await getPayload({ config })
    const { docs } = await payload.find({
      collection: 'pages',
      where: { slug: { equals: slug } },
      limit: 1,
    })
    return docs[0] || null
  },
  ['pages'],
  { tags: ['pages'], revalidate: false } // On-demand only
)

export default async function Page({ params }) {
  const { slug } = await params
  const page = await getPage(slug)
  
  if (!page) notFound()
  
  return <h1>{page.title}</h1>
}
```

## Payload Data Fetching Utilities

```typescript
// lib/payload.ts
import { getPayload } from 'payload'
import config from '@payload-config'
import { unstable_cache } from 'next/cache'
import type { Post, Page } from '@/payload-types'

export async function getPayloadInstance() {
  return getPayload({ config })
}

export const getPosts = unstable_cache(
  async (limit = 10): Promise<Post[]> => {
    const payload = await getPayloadInstance()
    const { docs } = await payload.find({
      collection: 'posts',
      where: { _status: { equals: 'published' } },
      sort: '-createdAt',
      limit,
    })
    return docs
  },
  ['posts'],
  { tags: ['posts'] }
)

export const getPageBySlug = unstable_cache(
  async (slug: string): Promise<Page | null> => {
    const payload = await getPayloadInstance()
    const { docs } = await payload.find({
      collection: 'pages',
      where: { slug: { equals: slug } },
      limit: 1,
    })
    return docs[0] || null
  },
  ['pages'],
  { tags: ['pages'] }
)
```

## Rendering Blocks

```tsx
import type { Page } from '@/payload-types'
import { FeaturedManufacturers } from '@/blocks/FeaturedManufacturers/Component'
import { ContactBlock } from '@/blocks/ContactBlock/Component'

const blockComponents = {
  'featured-manufacturers': FeaturedManufacturers,
  'contact-block': ContactBlock,
}

export function RenderBlocks({ blocks }: { blocks: Page['content'] }) {
  return (
    <>
      {blocks?.map((block, i) => {
        const Block = blockComponents[block.blockType]
        if (!Block) return null
        return <Block key={i} {...block} />
      })}
    </>
  )
}
```

## Composing Components

```tsx
// Server Component with Client children
import { Suspense } from 'react'
import { getPosts } from '@/lib/payload'
import { PostCard } from '@/components/PostCard' // Server
import { LikeButton } from '@/components/LikeButton' // Client

export default async function BlogPage() {
  const posts = await getPosts()
  
  return (
    <main>
      <h1>Blog</h1>
      <Suspense fallback={<div>Loading...</div>}>
        {posts.map(post => (
          <PostCard key={post.id} post={post}>
            <LikeButton postId={post.id} /> {/* Client */}
          </PostCard>
        ))}
      </Suspense>
    </main>
  )
}
```

## When to Use Client Components

Use `'use client'` only when you need:

- `useState`, `useEffect`, `useReducer`
- Event handlers (`onClick`, `onChange`)
- Browser APIs (`localStorage`, `window`)
- Third-party client libraries

```tsx
// components/Counter.tsx
'use client'

import { useState } from 'react'

export function Counter() {
  const [count, setCount] = useState(0)
  return <button onClick={() => setCount(c => c + 1)}>{count}</button>
}
```

## Streaming with Suspense

```tsx
import { Suspense } from 'react'

export default function Page() {
  return (
    <main>
      <h1>Dashboard</h1>
      <Suspense fallback={<StatsLoading />}>
        <Stats /> {/* Async Server Component */}
      </Suspense>
      <Suspense fallback={<PostsLoading />}>
        <RecentPosts /> {/* Async Server Component */}
      </Suspense>
    </main>
  )
}

async function Stats() {
  const data = await fetchStats() // Slow
  return <div>{data}</div>
}
```

---
*See `nextjs/caching` for cache strategies*