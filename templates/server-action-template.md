# Server Action Template

> **Skill ID**: `templates/server-action`  
> **Tags**: `templates`, `nextjs`, `server-actions`  
> **Difficulty**: Intermediate  
> **Dependencies**: `nextjs/server-actions`

## Description

Boilerplate for Next.js Server Actions with Payload CMS.

## Form Submission Action

```typescript
// app/actions/contact.ts
'use server'

import { z } from 'zod'
import { getPayload } from 'payload'
import config from '@payload-config'

const contactSchema = z.object({
  name: z.string().min(2),
  email: z.string().email(),
  message: z.string().min(10),
})

type State = {
  success: boolean
  message: string
  errors?: Record<string, string[]>
}

export async function submitContact(
  prevState: State,
  formData: FormData
): Promise<State> {
  const parsed = contactSchema.safeParse({
    name: formData.get('name'),
    email: formData.get('email'),
    message: formData.get('message'),
  })
  
  if (!parsed.success) {
    return {
      success: false,
      message: 'Validation failed',
      errors: parsed.error.flatten().fieldErrors,
    }
  }
  
  try {
    const payload = await getPayload({ config })
    
    await payload.create({
      collection: 'contacts',
      data: parsed.data,
    })
    
    return {
      success: true,
      message: 'Message sent successfully!',
    }
  } catch {
    return {
      success: false,
      message: 'Failed to send message',
    }
  }
}
```

## Revalidation Action

```typescript
// app/actions/cache.ts
'use server'

import { revalidateTag, revalidatePath } from 'next/cache'

export async function revalidateContent(tag: string) {
  revalidateTag(tag)
  return { revalidated: true, tag }
}

export async function revalidatePagePath(path: string) {
  revalidatePath(path)
  return { revalidated: true, path }
}
```

## Using in Client Component

```tsx
// components/ContactForm.tsx
'use client'

import { useFormState, useFormStatus } from 'react-dom'
import { submitContact } from '@/app/actions/contact'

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
      <input name="name" required />
      <input name="email" type="email" required />
      <textarea name="message" required />
      <SubmitButton />
      {state.message && (
        <p className={state.success ? 'success' : 'error'}>
          {state.message}
        </p>
      )}
    </form>
  )
}
```