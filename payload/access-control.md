# PayloadCMS Access Control

> **Skill ID**: `payload/access-control`  
> **Tags**: `payload`, `security`, `access-control`, `rbac`  
> **Difficulty**: Intermediate  
> **Dependencies**: `core/payload-fundamentals`  
> **Related**: `payload/collections`, `troubleshooting/access-issues`

## Description

Secure access control patterns including the critical Local API security rule.

## When to Use

- Restricting content access
- Implementing RBAC
- Row-level security
- Field-level permissions

## 🚨 CRITICAL: Local API Security

```typescript
// ❌ SECURITY BUG - Access control BYPASSED
await payload.find({
  collection: 'posts',
  user: someUser, // IGNORED! Runs with ADMIN privileges
})

// ✅ SECURE - Enforces user permissions
await payload.find({
  collection: 'posts',
  user: someUser,
  overrideAccess: false, // ✅ REQUIRED
})

// ✅ Intentional admin bypass (no user)
await payload.find({
  collection: 'posts',
  // No user, overrideAccess defaults to true
})
```

**Rule**: When passing `user` to Local API, ALWAYS set `overrideAccess: false`

## Access Control Types

### Collection-Level Access

```typescript
import type { Access } from 'payload'

// Boolean return
export const authenticated: Access = ({ req: { user } }) => Boolean(user)

// Query constraint (row-level security)
export const ownPostsOnly: Access = ({ req: { user } }) => {
  if (!user) return false
  if (user.roles?.includes('admin')) return true
  
  return {
    author: { equals: user.id },
  }
}

// Async access check
export const projectMemberAccess: Access = async ({ req }) => {
  const { user, payload } = req
  if (!user) return false
  if (user.roles?.includes('admin')) return true

  const project = await payload.findByID({
    collection: 'projects',
    id: req.id as string,
    depth: 0,
  })

  return project.members?.includes(user.id)
}
```

### Field-Level Access

```typescript
// ⚠️ Field access ONLY returns boolean (no query constraints)
{
  name: 'salary',
  type: 'number',
  access: {
    read: ({ req: { user }, doc }) => {
      if (user?.id === doc?.id) return true // Self
      return user?.roles?.includes('admin') // Admin
    },
    update: ({ req: { user } }) => user?.roles?.includes('admin'),
  },
}
```

## Common Access Patterns

```typescript
// access/anyone.ts
export const anyone: Access = () => true

// access/authenticated.ts
export const authenticated: Access = ({ req: { user } }) => Boolean(user)

// access/adminOnly.ts
export const adminOnly: Access = ({ req: { user } }) => {
  return user?.roles?.includes('admin')
}

// access/adminOrSelf.ts
export const adminOrSelf: Access = ({ req: { user } }) => {
  if (user?.roles?.includes('admin')) return true
  return { id: { equals: user?.id } }
}

// access/authenticatedOrPublished.ts
export const authenticatedOrPublished: Access = ({ req: { user } }) => {
  if (user) return true
  return { _status: { equals: 'published' } }
}
```

## Using Access in Collections

```typescript
import { authenticated, adminOnly, adminOrSelf } from '@/access'

export const Posts: CollectionConfig = {
  slug: 'posts',
  access: {
    read: authenticatedOrPublished,
    create: authenticated,
    update: adminOrSelf,
    delete: adminOnly,
  },
  fields: [...],
}
```

## Directory Structure

```
access/
├── anyone.ts
├── authenticated.ts
├── adminOnly.ts
├── adminOrSelf.ts
└── index.ts  // Export all
```

## Testing Access Control

```typescript
// Test with different user roles
const adminUser = { id: '1', roles: ['admin'] }
const editorUser = { id: '2', roles: ['editor'] }
const anonymousUser = null

// Test read access
const result = await payload.find({
  collection: 'posts',
  user: editorUser,
  overrideAccess: false, // ✅ Required
})
```

---
*See `troubleshooting/access-issues` for common problems*