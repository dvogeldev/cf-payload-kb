# PayloadCMS 3.0+ Fundamentals

> **Skill ID**: `core/payload-fundamentals`  
> **Tags**: `payload`, `core`, `essential`  
> **Difficulty**: Beginner  
> **Dependencies**: None  
> **Related**: `payload/collections`, `payload/hooks`, `cloudflare/d1-database`

## Description

Core PayloadCMS 3.0+ concepts and configuration patterns for Cloudflare deployments.

## When to Use

- Starting a new Payload project on Cloudflare
- Understanding Payload's architecture
- Configuring the main `payload.config.ts`

## Core Principles

1. **TypeScript-First**: Always use strict TypeScript
2. **Security-Critical**: Access control is paramount
3. **Type Generation**: Run `payload generate:types` after schema changes
4. **Transaction Safety**: Pass `req` to nested operations

## Minimal Cloudflare Config

```typescript
// payload.config.ts
import { buildConfig } from 'payload'
import { sqliteAdapter } from '@payloadcms/db-sqlite'
import { lexicalEditor } from '@payloadcms/richtext-lexical'
import path from 'path'
import { fileURLToPath } from 'url'

const filename = fileURLToPath(import.meta.url)
const dirname = path.dirname(filename)

export default buildConfig({
  admin: {
    user: 'users',
    importMap: { baseDir: path.resolve(dirname) },
  },
  collections: [Users, Media, Pages],
  globals: [Settings],
  editor: lexicalEditor(),
  secret: process.env.PAYLOAD_SECRET,
  typescript: {
    outputFile: path.resolve(dirname, 'payload-types.ts'),
  },
  db: sqliteAdapter({
    client: { url: process.env.DATABASE_URL },
    idType: 'uuid', // Required for Cloudflare D1
  }),
})
```

## Getting Payload Instance

```typescript
// In Server Components or API routes
import { getPayload } from 'payload'
import config from '@payload-config'

export async function getData() {
  const payload = await getPayload({ config })
  return payload.find({ collection: 'posts' })
}
```

## Project Structure

```
src/
├── access/              # Access control functions
├── app/
│   ├── (frontend)/      # Public pages
│   └── (payload)/       # Admin panel
├── blocks/              # Block configs + components
├── collections/         # Collection configs with hooks/
├── components/          # Reusable UI
├── fields/              # Shared field configs
├── globals/             # Global configs
├── hooks/               # Shared hooks
├── utilities/           # Helper functions
└── payload.config.ts
```

## Validation Commands

```bash
# Type check
tsc --noEmit

# Generate types
pnpm payload generate:types

# Generate import map
pnpm payload generate:importmap
```

## Key Constraints (Cloudflare)

- **UUID IDs only**: `idType: 'uuid'`
- **No MongoDB/Postgres**: D1 (SQLite) only
- **No sharp**: Use Cloudflare Images or skip transforms
- **No Node.js APIs**: No `fs`, `crypto`, etc.

---
*See `cloudflare/d1-database` for database specifics*