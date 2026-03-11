# Cloudflare R2 Storage

> **Skill ID**: `cloudflare/r2-storage`  
> **Tags**: `cloudflare`, `r2`, `storage`, `media`  
> **Difficulty**: Intermediate  
> **Dependencies**: `core/cloudflare-essentials`  
> **Related**: `payload/collections`, `cloudflare/bindings`

## Description

Cloudflare R2 object storage configuration for Payload CMS media handling.

## When to Use

- Configuring media uploads
- Organizing files with prefixes
- Setting up CDN delivery

## R2 Plugin Setup

```typescript
// payload.config.ts
import { r2Storage } from '@payloadcms/storage-r2'

export default buildConfig({
  plugins: [
    r2Storage({
      collections: {
        media: {
          prefix: 'media',
        },
      },
      bucket: process.env.R2_BUCKET,
      config: {
        endpoint: process.env.R2_ENDPOINT,
        accessKeyId: process.env.R2_ACCESS_KEY_ID,
        secretAccessKey: process.env.R2_SECRET_ACCESS_KEY,
        region: 'auto',
      },
    }),
  ],
})
```

## R2 Binding Setup

```toml
# wrangler.toml
[[r2_buckets]]
binding = "BUCKET"
bucket_name = "my-media-bucket"
```

```typescript
// Direct R2 binding usage
export default {
  async fetch(request, env) {
    const object = await env.BUCKET.get('media/image.jpg')
    return new Response(object.body)
  }
}
```

## Media Collection with Prefixing

```typescript
export const Media: CollectionConfig = {
  slug: 'media',
  upload: {
    staticDir: 'media', // Local dev
    mimeTypes: ['image/*', 'video/*', 'application/pdf'],
    // No imageSizes - sharp not available on Cloudflare
  },
  fields: [
    { name: 'alt', type: 'text' },
    {
      name: 'prefix',
      type: 'text',
      admin: { readOnly: true },
    },
    {
      name: 'manufacturer',
      type: 'relationship',
      relationTo: 'manufacturers',
    },
  ],
  folders: true, // Enable folder organization
  hooks: {
    beforeChange: [
      async ({ data, req }) => {
        if (data.manufacturer) {
          const mfr = await req.payload.findByID({
            collection: 'manufacturers',
            id: data.manufacturer,
            depth: 0,
          })
          data.prefix = `manufacturers/${mfr.slug}/`
        }
        return data
      },
    ],
  },
}
```

## Getting Media URLs

```typescript
// utilities/getMediaUrl.ts
export function getMediaUrl(media: Media): string {
  if (!media?.filename) return ''
  
  const prefix = media.prefix || 'media'
  const cdnUrl = process.env.NEXT_PUBLIC_CDN_URL || ''
  
  return `${cdnUrl}/${prefix}/${media.filename}`
}

// Usage in components
import { getMediaUrl } from '@/utilities/getMediaUrl'

export function Image({ media }) {
  return <img src={getMediaUrl(media)} alt={media.alt} />
}
```

## CDN Configuration

```typescript
// For public R2 buckets with custom domain
const cdnUrl = 'https://cdn.yourdomain.com'

// Environment variables
// .env
NEXT_PUBLIC_CDN_URL=https://cdn.yourdomain.com
R2_BUCKET=my-media-bucket
R2_ENDPOINT=https://xxx.r2.cloudflarestorage.com
R2_ACCESS_KEY_ID=xxx
R2_SECRET_ACCESS_KEY=xxx
```

## Image Handling (No Sharp)

```typescript
// ❌ Cannot use imageSizes on Cloudflare
upload: {
  imageSizes: [ // Won't work
    { name: 'thumbnail', width: 300, height: 300 },
  ],
}

// ✅ Use Cloudflare Images or serve originals
// Option 1: Cloudflare Images (separate service)
// Option 2: CSS-based responsive images
// Option 3: Client-side resizing libraries
```

## R2 Operations

```typescript
// Direct R2 operations via binding
async function uploadToR2(env, key: string, data: ArrayBuffer) {
  await env.BUCKET.put(key, data, {
    httpMetadata: {
      contentType: 'image/jpeg',
    },
  })
}

async function deleteFromR2(env, key: string) {
  await env.BUCKET.delete(key)
}

async function listR2Objects(env, prefix: string) {
  const list = await env.BUCKET.list({ prefix })
  return list.objects
}
```

## R2 Pricing

- **Free**: 10GB storage, 10M reads/mo
- **Storage**: $0.015/GB/mo (beyond free)
- **Reads**: Free (no egress fees!)

---
*See `payload/collections` for Media collection setup*