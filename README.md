# PayloadCMS + Cloudflare Knowledge Base

A modular, skill-based knowledge base optimized for LLM consumption. Designed for PayloadCMS 3.0+ projects deployed on Cloudflare.

## Stack

- **CMS**: PayloadCMS 3.0+ (Beta/Stable)
- **Framework**: Next.js 14/15 (App Router)
- **Platform**: Cloudflare Pages, Workers
- **Database**: Cloudflare D1 (SQLite)
- **Storage**: Cloudflare R2
- **Language**: TypeScript (Strict)
- **Styling**: Tailwind CSS
- **Package Manager**: pnpm

## Quick Start

### For LLMs

1. **Start with core modules** to understand fundamentals:
   - `core/payload-fundamentals.md`
   - `core/cloudflare-essentials.md`
   - `core/nextjs-app-router.md`

2. **Load specific skills** based on the task:
   - Collections: `payload/collections.md`
   - Hooks: `payload/hooks.md`
   - Caching: `nextjs/caching.md`

3. **Reference troubleshooting** when errors occur:
   - `troubleshooting/cloudflare-errors.md`
   - `troubleshooting/payload-errors.md`

### For Developers

Use the `INDEX.md` for navigation or `MANIFEST.json` for programmatic access.

## Directory Structure

```
knowledge-base/
├── README.md           # This file
├── INDEX.md            # Human-readable navigation
├── MANIFEST.json       # Machine-readable metadata
├── core/               # Essential fundamentals
│   ├── payload-fundamentals.md
│   ├── cloudflare-essentials.md
│   └── nextjs-app-router.md
├── payload/            # PayloadCMS specifics
│   ├── collections.md
│   ├── globals.md
│   ├── hooks.md
│   ├── access-control.md
│   └── admin-ui.md
├── cloudflare/         # Cloudflare platform
│   ├── d1-database.md
│   ├── r2-storage.md
│   ├── workers-constraints.md
│   └── bindings.md
├── nextjs/             # Next.js patterns
│   ├── server-components.md
│   ├── server-actions.md
│   ├── caching.md
│   └── routing.md
├── patterns/           # Integration patterns
│   ├── revalidation.md
│   ├── integration.md
│   └── typescript.md
├── troubleshooting/    # Error resolution
│   ├── cloudflare-errors.md
│   ├── payload-errors.md
│   └── hook-loops.md
└── templates/          # Boilerplate code
    ├── collection-template.md
    ├── hook-template.md
    ├── access-template.md
    ├── api-route-template.md
    └── server-action-template.md
```

## Skill Module Format

Each skill module follows a consistent format:

```markdown
# Skill Title

> **Skill ID**: `category/skill-name`
> **Tags**: `tag1`, `tag2`
> **Difficulty**: Beginner | Intermediate | Advanced
> **Dependencies**: `other/skill`
> **Related**: `related/skill`

## Description
Brief explanation of what this skill covers.

## When to Use
- Scenario 1
- Scenario 2

## Content
Actual knowledge with code examples.

---
*See `related/skill` for more*
```

## Non-Negotiable Rules

These rules must **NEVER** be violated:

### Database
- ❌ **Never** MongoDB, PostgreSQL
- ✅ **Always** D1 (SQLite) with `idType: 'uuid'`

### Storage
- ❌ **Never** S3, Cloudinary, sharp
- ✅ **Always** R2 storage

### Caching
- ❌ **Never** `export const revalidate = 60`
- ✅ **Always** `revalidateTag()` / `revalidatePath()`

### Security
- ❌ **Never** pass `user` without `overrideAccess: false`
- ✅ **Always** pass `req` to nested operations in hooks

### Edge
- ❌ **Never** use `middleware.ts`
- ❌ **Never** use Node.js-specific APIs
- ✅ **Always** use Web APIs

## Usage Patterns

### Loading by Task

```javascript
// For creating a new collection
const skills = [
  'core/payload-fundamentals',
  'payload/collections',
  'payload/hooks',
  'templates/collection',
]
```

### Loading by Error

```javascript
// When encountering Cloudflare deployment errors
const skills = [
  'troubleshooting/cloudflare-errors',
  'cloudflare/workers-constraints',
]
```

### Lazy Loading

Start with `core/*` modules, then load specific skills as needed based on the current task.

## Contributing

### Adding a New Skill

1. Create file in appropriate category folder
2. Follow the skill module format
3. Update `MANIFEST.json` with metadata
4. Add to `INDEX.md` navigation

### Updating Existing Skills

1. Edit the skill file
2. Update `lastUpdated` in `MANIFEST.json`

## Resources

- [PayloadCMS Docs](https://payloadcms.com/docs)
- [PayloadCMS LLM Context](https://payloadcms.com/llms-full.txt)
- [Cloudflare Docs](https://developers.cloudflare.com)
- [Next.js Docs](https://nextjs.org/docs)

---

**Version**: 1.0.0  
**Last Updated**: March 2026