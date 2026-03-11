# Hook Loop Troubleshooting

> **Skill ID**: `troubleshooting/hook-loops`  
> **Tags**: `troubleshooting`, `hooks`, `recursion`, `debugging`  
> **Difficulty**: Intermediate  
> **Dependencies**: `payload/hooks`  
> **Related**: `troubleshooting/payload-errors`, `patterns/revalidation`

## Description

Detecting and fixing infinite hook loops in Payload CMS.

## When to Use

- Debugging CPU spikes
- Fixing timeouts on save
- Understanding hook execution order

## Identifying Hook Loops

**Symptoms**:
- Page hangs on save
- CPU usage spikes
- Request timeout
- Memory exhaustion
- Repeated log entries

**Debug logging**:
```typescript
const afterChange: CollectionAfterChangeHook = async ({ doc, req, context }) => {
  console.log('Hook called:', {
    docId: doc.id,
    context,
    callCount: (global.hookCallCount = (global.hookCallCount || 0) + 1),
  })
  // If callCount increases rapidly, you have a loop
}
```

## Common Causes

### 1. Update in afterChange

```typescript
// ❌ INFINITE LOOP
const afterChange: CollectionAfterChangeHook = async ({ doc, req }) => {
  await req.payload.update({
    collection: 'posts',
    id: doc.id,
    data: { viewCount: doc.viewCount + 1 },
    req,
  })
  // This triggers afterChange again!
}
```

### 2. Create in afterChange

```typescript
// ❌ Can cause chain reaction
const afterChange: CollectionAfterChangeHook = async ({ doc, req }) => {
  await req.payload.create({
    collection: 'notifications',
    data: { message: 'Post updated' },
    req,
  })
  // If notifications has afterChange that touches posts...
}
```

## Solutions

### Solution 1: Context Flag

```typescript
const afterChange: CollectionAfterChangeHook = async ({ doc, req, context }) => {
  // ✅ Check context before proceeding
  if (context?.skipViewCount) return doc
  
  await req.payload.update({
    collection: 'posts',
    id: doc.id,
    data: { viewCount: doc.viewCount + 1 },
    context: { skipViewCount: true }, // ✅ Set flag
    req,
  })
  
  return doc
}
```

### Solution 2: Operation Check

```typescript
const afterChange: CollectionAfterChangeHook = async ({ 
  doc, 
  req, 
  operation,
  previousDoc,
}) => {
  // ✅ Only on create, not update
  if (operation !== 'create') return doc
  
  // Or check if specific field changed
  if (doc.status === previousDoc?.status) return doc
  
  await sendNotification(doc)
  return doc
}
```

### Solution 3: Field Comparison

```typescript
const afterChange: CollectionAfterChangeHook = async ({ 
  doc, 
  previousDoc,
  req,
}) => {
  // ✅ Only proceed if relevant field changed
  if (doc.featured === previousDoc?.featured) return doc
  
  revalidateTag('featured-posts')
  return doc
}
```

### Solution 4: Depth Limit

```typescript
const afterChange: CollectionAfterChangeHook = async ({ doc, req, context }) => {
  const depth = context?.hookDepth || 0
  
  // ✅ Limit recursion depth
  if (depth > 2) {
    console.warn('Hook depth exceeded')
    return doc
  }
  
  await req.payload.update({
    collection: 'related',
    id: doc.relatedId,
    data: { lastUpdated: new Date() },
    context: { hookDepth: depth + 1 },
    req,
  })
  
  return doc
}
```

## Best Practices

1. **Always use context flags** for hooks that modify data
2. **Check operation type** before running logic
3. **Compare previous values** to avoid unnecessary updates
4. **Add logging** during development
5. **Use separate hooks** for different concerns
6. **Test with bulk operations** to catch issues early

## Revalidation-Specific Pattern

```typescript
// ✅ Safe revalidation hook
export const revalidateOnChange: CollectionAfterChangeHook = ({
  doc,
  req: { context },
}) => {
  // Skip during bulk operations or seeding
  if (context?.disableRevalidate) return doc
  
  // Revalidation doesn't trigger hooks
  revalidateTag('collection-tag')
  
  return doc
}
```

## Testing for Loops

```typescript
// Test hook in isolation
const mockDoc = { id: '1', title: 'Test' }
const mockReq = {
  payload: {
    update: jest.fn(),
  },
}

await afterChangeHook({
  doc: mockDoc,
  req: mockReq,
  context: {},
})

// Should only be called once
expect(mockReq.payload.update).toHaveBeenCalledTimes(1)
```

---
*See `payload/hooks` for complete hook patterns*