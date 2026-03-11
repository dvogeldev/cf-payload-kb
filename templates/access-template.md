# Access Control Template

> **Skill ID**: `templates/access`  
> **Tags**: `templates`, `payload`, `access-control`  
> **Difficulty**: Intermediate  
> **Dependencies**: `payload/access-control`

## Description

Boilerplate for Payload CMS access control functions.

## Basic Access Functions

```typescript
// access/index.ts
import type { Access } from 'payload'

export const anyone: Access = () => true

export const authenticated: Access = ({ req: { user } }) => Boolean(user)

export const adminOnly: Access = ({ req: { user } }) => {
  return user?.roles?.includes('admin') ?? false
}

export const editorOrAdmin: Access = ({ req: { user } }) => {
  return user?.roles?.includes('admin') || user?.roles?.includes('editor')
}
```

## Row-Level Access

```typescript
// access/ownDocuments.ts
import type { Access } from 'payload'

export const ownDocumentsOrAdmin: Access = ({ req: { user } }) => {
  if (!user) return false
  if (user.roles?.includes('admin')) return true
  
  return {
    author: { equals: user.id },
  }
}
```

## Published or Authenticated

```typescript
// access/authenticatedOrPublished.ts
import type { Access } from 'payload'

export const authenticatedOrPublished: Access = ({ req: { user } }) => {
  if (user) return true
  return { _status: { equals: 'published' } }
}
```

## Field-Level Access

```typescript
// access/fieldAccess.ts
import type { FieldAccess } from 'payload'

export const adminOnlyField: FieldAccess = ({ req: { user } }) => {
  return user?.roles?.includes('admin') ?? false
}
```