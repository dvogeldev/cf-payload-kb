# TypeScript Best Practices

> **Skill ID**: `patterns/typescript`  
> **Tags**: `typescript`, `patterns`, `types`  
> **Difficulty**: Intermediate  
> **Dependencies**: `core/payload-fundamentals`  
> **Related**: `payload/collections`, `nextjs/server-components`

## Description

TypeScript patterns for Payload CMS + Cloudflare projects.

## When to Use

- Setting up strict TypeScript
- Working with generated types
- Type-safe data fetching

## tsconfig.json

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "lib": ["dom", "dom.iterable", "ES2022"],
    "allowJs": true,
    "skipLibCheck": true,
    "strict": true,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "preserve",
    "incremental": true,
    "paths": {
      "@/*": ["./src/*"],
      "@payload-config": ["./src/payload.config.ts"]
    },
    "plugins": [{ "name": "next" }]
  },
  "include": ["next-env.d.ts", "**/*.ts", "**/*.tsx", ".next/types/**/*.ts"],
  "exclude": ["node_modules"]
}
```

## Generated Types

```bash
# Generate after schema changes
pnpm payload generate:types
```

```typescript
// Import generated types
import type { Page, Post, User, Media } from '@/payload-types'

// Use in components
interface PostCardProps {
  post: Post
}

export function PostCard({ post }: PostCardProps) {
  return <h2>{post.title}</h2>
}
```

## Type-Safe Payload Operations

```typescript
import { getPayload } from 'payload'
import config from '@payload-config'
import type { Page } from '@/payload-types'

async function getPages(): Promise<Page[]> {
  const payload = await getPayload({ config })
  const { docs } = await payload.find({
    collection: 'pages',
    where: { _status: { equals: 'published' } },
  })
  return docs
}
```

## Collection Config Typing

```typescript
import type { CollectionConfig, Field } from 'payload'

// Reusable field
const slugField: Field = {
  name: 'slug',
  type: 'text',
  unique: true,
  index: true,
}

// Typed collection
export const Pages: CollectionConfig = {
  slug: 'pages',
  fields: [
    { name: 'title', type: 'text', required: true },
    slugField,
  ],
}
```

## Hook Types

```typescript
import type {
  CollectionBeforeChangeHook,
  CollectionAfterChangeHook,
  CollectionBeforeValidateHook,
  FieldHook,
} from 'payload'
import type { Post } from '@/payload-types'

export const beforeChangeHook: CollectionBeforeChangeHook<Post> = ({
  data,
  req,
  operation,
  originalDoc,
}) => {
  // data and originalDoc are typed as Post
  return data
}

export const afterChangeHook: CollectionAfterChangeHook<Post> = ({
  doc,
  previousDoc,
  req,
}) => {
  // doc and previousDoc are typed as Post
  return doc
}
```

## Access Control Types

```typescript
import type { Access, FieldAccess } from 'payload'
import type { User } from '@/payload-types'

export const adminOnly: Access<User> = ({ req: { user } }) => {
  return user?.roles?.includes('admin') ?? false
}

export const fieldAdminOnly: FieldAccess<{ id: string }, User> = ({
  req: { user },
  doc,
}) => {
  return user?.roles?.includes('admin') ?? false
}
```

## Server Component Props

```typescript
import type { Metadata } from 'next'

// Page props with params
type PageProps = {
  params: Promise<{ slug: string }>
  searchParams?: Promise<{ [key: string]: string | string[] | undefined }>
}

export default async function Page({ params }: PageProps) {
  const { slug } = await params
  // ...
}

// generateMetadata
export async function generateMetadata({ params }: PageProps): Promise<Metadata> {
  const { slug } = await params
  return { title: slug }
}
```

## Utility Types

```typescript
// Extract document type from collection
type DocumentFromCollection<T> = T extends { docs: infer D } ? D : never

// Make specific fields optional
type WithOptional<T, K extends keyof T> = Omit<T, K> & Partial<Pick<T, K>>

// Create input type (without id, timestamps)
type CreateInput<T> = Omit<T, 'id' | 'createdAt' | 'updatedAt'>

// Usage
type CreatePostInput = CreateInput<Post>
```

## Validation Commands

```bash
# Type check without emitting
pnpm tsc --noEmit

# Watch mode
pnpm tsc --noEmit --watch

# Check specific file
pnpm tsc --noEmit src/collections/Posts.ts
```

## Common Type Errors

```typescript
// Error: Object is possibly 'undefined'
const title = page.title // ❌
const title = page?.title ?? 'Untitled' // ✅

// Error: Type 'string | undefined' not assignable
const slug: string = params.slug // ❌
const slug: string = params.slug! // ✅ (if certain)
const slug = params.slug ?? '' // ✅ (safer)

// Error: Property does not exist on type
interface MyType { name: string }
const obj: MyType = { name: 'test' }
obj.age = 30 // ❌
```

---
*See `payload/collections` for collection typing*