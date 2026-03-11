# Next.js Server Actions

> **Skill ID**: `nextjs/server-actions`  
> **Tags**: `nextjs`, `server-actions`, `forms`  
> **Difficulty**: Intermediate  
> **Dependencies**: `core/nextjs-app-router`  
> **Related**: `nextjs/caching`, `payload/hooks`

## Description

Server Actions for form handling and mutations with Payload CMS.

## When to Use

- Form submissions
- Data mutations
- Triggering revalidation
- User interactions that modify data

## Basic Server Action

```typescript
// app/actions.ts
'use server'

import { revalidateTag } from 'next/cache'
import { getPayload } from 'payload'
import config from '@payload-config'

export async function createPost(formData: FormData) {
  const payload = await getPayload({ config })
  
  const title = formData.get('title') as string
  const content = formData.get('content') as string
  
  const post = await payload.create({
    collection: 'posts',
    data: { title, content, status: 'draft' },
  })
  
  revalidateTag('posts')
  
  return { success: true, id: post.id }
}
```

## Using in Forms

```tsx
// app/(frontend)/new-post/page.tsx
import { createPost } from '@/app/actions'

export default function NewPostPage() {
  return (
    <form action={createPost}>
      <input name="title" placeholder="Title" required />
      <textarea name="content" placeholder="Content" />
      <button type="submit">Create Post</button>
    </form>
  )
}
```

## With useFormState

```tsx
// components/ContactForm.tsx
'use client'

import { useFormState, useFormStatus } from 'react-dom'
import { submitContact } from '@/app/actions'

function SubmitButton() {
  const { pending } = useFormStatus()
  return (
    <button type="submit" disabled={pending}>
      {pending ? 'Sending...' : 'Send'}
    </button>
  )
}

export function ContactForm() {
  const [state, formAction] = useFormState(submitContact, {
    success: false,
    message: '',
  })
  
  return (
    <form action={formAction}>
      <input name="email" type="email" required />
      <textarea name="message" required />
      <SubmitButton />
      {state.message && <p>{state.message}</p>}
    </form>
  )
}
```

```typescript
// app/actions.ts
'use server'

import { z } from 'zod'

const contactSchema = z.object({
  email: z.string().email(),
  message: z.string().min(10),
})

export async function submitContact(
  prevState: { success: boolean; message: string },
  formData: FormData
) {
  const parsed = contactSchema.safeParse({
    email: formData.get('email'),
    message: formData.get('message'),
  })
  
  if (!parsed.success) {
    return { success: false, message: 'Invalid data' }
  }
  
  const payload = await getPayload({ config })
  
  await payload.create({
    collection: 'contacts',
    data: parsed.data,
  })
  
  return { success: true, message: 'Message sent!' }
}
```

## Revalidation Actions

```typescript
// app/actions.ts
'use server'

import { revalidateTag, revalidatePath } from 'next/cache'

export async function revalidateContent(tag: string) {
  revalidateTag(tag)
}

export async function revalidatePagePath(path: string) {
  revalidatePath(path)
}

export async function clearAllCache() {
  // Revalidate all major tags
  revalidateTag('pages')
  revalidateTag('posts')
  revalidateTag('manufacturers')
  revalidateTag('main-nav')
}
```

## Auth Actions

```typescript
// app/actions/auth.ts
'use server'

import { cookies } from 'next/headers'
import { getPayload } from 'payload'
import config from '@payload-config'

export async function login(formData: FormData) {
  const email = formData.get('email') as string
  const password = formData.get('password') as string
  
  const payload = await getPayload({ config })
  
  try {
    const result = await payload.login({
      collection: 'users',
      data: { email, password },
    })
    
    // Set cookie
    const cookieStore = await cookies()
    cookieStore.set('payload-token', result.token, {
      httpOnly: true,
      secure: true,
      sameSite: 'strict',
    })
    
    return { success: true }
  } catch (error) {
    return { success: false, message: 'Invalid credentials' }
  }
}

export async function logout() {
  const cookieStore = await cookies()
  cookieStore.delete('payload-token')
  return { success: true }
}
```

## Optimistic Updates

```tsx
'use client'

import { useOptimistic } from 'react'
import { likePost } from '@/app/actions'

export function LikeButton({ postId, initialLikes }) {
  const [optimisticLikes, addOptimisticLike] = useOptimistic(
    initialLikes,
    (state) => state + 1
  )
  
  async function handleLike() {
    addOptimisticLike(null)
    await likePost(postId)
  }
  
  return (
    <form action={handleLike}>
      <button type="submit">❤️ {optimisticLikes}</button>
    </form>
  )
}
```

## Error Handling

```typescript
'use server'

export async function updatePost(id: string, data: unknown) {
  try {
    const payload = await getPayload({ config })
    
    await payload.update({
      collection: 'posts',
      id,
      data,
    })
    
    revalidateTag('posts')
    return { success: true }
  } catch (error) {
    console.error('Update failed:', error)
    return { 
      success: false, 
      error: error instanceof Error ? error.message : 'Unknown error' 
    }
  }
}
```

---
*See `patterns/revalidation` for cache invalidation patterns*