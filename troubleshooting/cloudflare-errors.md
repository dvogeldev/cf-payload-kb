# Cloudflare Error Troubleshooting

> **Skill ID**: `troubleshooting/cloudflare-errors`  
> **Tags**: `troubleshooting`, `cloudflare`, `errors`, `debugging`  
> **Difficulty**: Advanced  
> **Dependencies**: `cloudflare/workers-constraints`  
> **Related**: `troubleshooting/payload-errors`, `cloudflare/bindings`

## Description

Common Cloudflare deployment errors and solutions.

## When to Use

- Debugging deployment failures
- Resolving runtime errors
- Understanding edge limitations

## Error: "sharp is not supported"

```
Error: Could not load the "sharp" module
```

**Cause**: `sharp` requires native binaries not available on Workers.

**Solution**:
```typescript
// payload.config.ts
// Remove imageSizes from upload config
upload: {
  staticDir: 'media',
  // imageSizes: [], // ❌ Remove this
}
```

## Error: "Cannot find module 'fs'"

```
Error: Cannot find module 'fs'
```

**Cause**: Node.js built-in modules not available.

**Solution**:
```typescript
// ❌ Don't use Node.js APIs
import fs from 'fs'

// ✅ Use R2 for file operations
const file = await env.BUCKET.get('path/to/file')

// ✅ Or use Web APIs
const response = await fetch('/api/data')
```

## Error: "crypto is not defined"

```
ReferenceError: crypto is not defined
```

**Solution**:
```typescript
// ✅ Use Web Crypto API
const uuid = crypto.randomUUID()
const hash = await crypto.subtle.digest('SHA-256', data)
```

## Error: "Script too large"

```
Error: Script size exceeds the maximum allowed size
```

**Cause**: Bundle > 10MB after compression.

**Solution**:
- Remove unused dependencies
- Dynamic imports for large modules
- Check for bundled node_modules

```typescript
// Dynamic import
const heavyModule = await import('heavy-module')
```

## Error: "Exceeded subrequest limit"

```
Error: Too many subrequests
```

**Cause**: More than 50 fetch requests in one invocation.

**Solution**:
```typescript
// ❌ Too many parallel requests
const results = await Promise.all(
  urls.map(url => fetch(url)) // 100 URLs
)

// ✅ Batch requests
const batches = chunk(urls, 10)
for (const batch of batches) {
  await Promise.all(batch.map(fetch))
}
```

## Error: "D1 database not found"

```
Error: D1_ERROR: no such table
```

**Solution**:
```bash
# Run migrations
pnpm wrangler d1 migrations apply DATABASE_NAME --local

# For production
pnpm wrangler d1 migrations apply DATABASE_NAME --remote
```

## Error: "R2 access denied"

```
Error: R2 object not found or access denied
```

**Check**:
1. Bucket name matches wrangler.toml
2. Binding is correct
3. Object key is valid

```toml
# wrangler.toml
[[r2_buckets]]
binding = "BUCKET"  # Must match code
bucket_name = "my-bucket"  # Must exist
```

## Error: "middleware.ts not executing"

**Cause**: Cloudflare Pages doesn't support Next.js middleware.

**Solution**:
```typescript
// ❌ middleware.ts won't run

// ✅ Use route handlers instead
// app/api/auth/route.ts
export async function GET(request: Request) {
  // Auth logic here
}
```

## Error: "revalidate not working"

**Cause**: ISR with seconds not supported.

**Solution**:
```typescript
// ❌ Doesn't work on Cloudflare
export const revalidate = 60

// ✅ Use on-demand revalidation
import { revalidateTag } from 'next/cache'
revalidateTag('my-tag')
```

## Debugging Commands

```bash
# View logs
pnpm wrangler pages deployment tail

# Test locally with constraints
pnpm wrangler pages dev .vercel/output/static --local

# Check D1
pnpm wrangler d1 execute DATABASE --command "SELECT * FROM posts LIMIT 5"

# List R2 objects
pnpm wrangler r2 object list BUCKET --prefix media/
```

## Cloudflare Dashboard Checks

1. **Pages > Deployments**: Check build logs
2. **Pages > Functions**: View function invocations
3. **D1 > Databases**: Verify database exists
4. **R2 > Buckets**: Check bucket and objects
5. **Settings > Environment Variables**: Verify secrets

---
*See `cloudflare/workers-constraints` for full limitations*