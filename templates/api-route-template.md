# API Route Template

> **Skill ID**: `templates/api-route`  
> **Tags**: `templates`, `nextjs`, `api`  
> **Difficulty**: Intermediate  
> **Dependencies**: `nextjs/routing`

## Description

Boilerplate for Next.js API routes with Payload CMS.

## Revalidation Endpoint

```typescript
// app/api/revalidate/route.ts
import { revalidateTag } from 'next/cache'
import { NextResponse } from 'next/server'

export async function POST(request: Request) {
  try {
    const { secret, tag } = await request.json()
    
    if (secret !== process.env.REVALIDATION_SECRET) {
      return NextResponse.json(
        { error: 'Invalid secret' },
        { status: 401 }
      )
    }
    
    if (!tag) {
      return NextResponse.json(
        { error: 'Tag required' },
        { status: 400 }
      )
    }
    
    revalidateTag(tag)
    return NextResponse.json({ revalidated: true, tag })
  } catch {
    return NextResponse.json(
      { error: 'Invalid request' },
      { status: 400 }
    )
  }
}
```

## Data Endpoint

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
    where: { _status: { equals: 'published' } },
    limit,
  })
  
  return NextResponse.json(posts)
}
```

## Protected Endpoint

```typescript
// app/api/protected/route.ts
import { NextResponse } from 'next/server'
import { getPayload } from 'payload'
import config from '@payload-config'
import { cookies } from 'next/headers'

export async function GET() {
  const cookieStore = await cookies()
  const token = cookieStore.get('payload-token')?.value
  
  if (!token) {
    return NextResponse.json(
      { error: 'Unauthorized' },
      { status: 401 }
    )
  }
  
  const payload = await getPayload({ config })
  
  // Verify token and get user
  const { user } = await payload.verifyToken({ token })
  
  if (!user) {
    return NextResponse.json(
      { error: 'Invalid token' },
      { status: 401 }
    )
  }
  
  return NextResponse.json({ user })
}
```