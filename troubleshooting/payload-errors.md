# Payload Error Troubleshooting

> **Skill ID**: `troubleshooting/payload-errors`  
> **Tags**: `troubleshooting`, `payload`, `errors`, `debugging`  
> **Difficulty**: Advanced  
> **Dependencies**: `core/payload-fundamentals`  
> **Related**: `payload/hooks`, `payload/access-control`

## Description

Common Payload CMS errors and solutions.

## When to Use

- Debugging Payload configuration
- Resolving runtime errors
- Fixing hook issues

## Error: "Access control bypassed"

**Symptom**: Users see data they shouldn't.

**Cause**: Missing `overrideAccess: false`.

```typescript
// ❌ Access bypassed
await payload.find({
  collection: 'posts',
  user: someUser,
})

// ✅ Access enforced
await payload.find({
  collection: 'posts',
  user: someUser,
  overrideAccess: false,
})
```

## Error: "Infinite hook loop"

**Symptom**: CPU spike, timeout, or crash.

**Cause**: Hook triggers itself.

```typescript
// ❌ Infinite loop
const afterChange: CollectionAfterChangeHook = async ({ doc, req }) => {
  await req.payload.update({
    collection: 'posts',
    id: doc.id,
    data: { count: doc.count + 1 },
    req,
  })
}

// ✅ With context flag
const afterChange: CollectionAfterChangeHook = async ({ doc, req, context }) => {
  if (context?.skipHook) return doc
  
  await req.payload.update({
    collection: 'posts',
    id: doc.id,
    data: { count: doc.count + 1 },
    context: { skipHook: true },
    req,
  })
  return doc
}
```

## Error: "Transaction failed"

**Symptom**: Partial data saved, inconsistent state.

**Cause**: Missing `req` in nested operations.

```typescript
// ❌ Separate transaction
await req.payload.create({
  collection: 'logs',
  data: { action: 'created' },
})

// ✅ Same transaction
await req.payload.create({
  collection: 'logs',
  data: { action: 'created' },
  req, // ✅ Pass req
})
```

## Error: "Types out of sync"

**Symptom**: TypeScript errors after schema changes.

**Solution**:
```bash
pnpm payload generate:types
pnpm tsc --noEmit  # Verify
```

## Error: "Import map not found"

**Symptom**: Admin panel components not loading.

**Solution**:
```bash
pnpm payload generate:importmap
```

## Error: "Field validation failed"

**Symptom**: Save fails with validation error.

**Debug**:
```typescript
// Check what data is being sent
hooks: {
  beforeValidate: [
    ({ data }) => {
      console.log('Validating:', JSON.stringify(data, null, 2))
      return data
    },
  ],
}
```

## Error: "Relationship not found"

**Symptom**: Related document returns null or error.

**Causes**:
1. Document deleted but reference remains
2. Incorrect `relationTo` value
3. Access control blocking read

```typescript
// Check with depth
const doc = await payload.findByID({
  collection: 'posts',
  id: postId,
  depth: 2, // Populate relationships
})

console.log('Author:', doc.author) // Check if populated
```

## Error: "Point field not supported"

**Cause**: D1/SQLite doesn't support geospatial.

**Solution**:
```typescript
// ❌ Not supported
{ name: 'location', type: 'point' }

// ✅ Use separate fields
{ name: 'latitude', type: 'number' },
{ name: 'longitude', type: 'number' },
```

## Error: "Slug not unique"

**Cause**: Duplicate slug in database.

**Solution**:
```typescript
// Auto-generate unique slugs
beforeValidate: [
  async ({ data, req, operation }) => {
    if (operation === 'create' && data.title) {
      let slug = slugify(data.title)
      let counter = 0
      
      while (true) {
        const existing = await req.payload.find({
          collection: 'posts',
          where: { slug: { equals: counter ? `${slug}-${counter}` : slug } },
          limit: 1,
        })
        
        if (!existing.docs.length) break
        counter++
      }
      
      data.slug = counter ? `${slug}-${counter}` : slug
    }
    return data
  },
],
```

## Debug Mode

```typescript
// Enable debug logging
export default buildConfig({
  debug: process.env.NODE_ENV === 'development',
  // ...
})
```

## Useful Debugging Queries

```typescript
// Check collection stats
const count = await payload.count({ collection: 'posts' })
console.log('Total posts:', count.totalDocs)

// Find by specific criteria
const { docs } = await payload.find({
  collection: 'posts',
  where: { status: { equals: 'draft' } },
  limit: 100,
})
console.log('Draft posts:', docs.length)
```

---
*See `payload/hooks` for hook patterns*