# Knowledge Base Index

> **Last Updated**: March 2026  
> **Stack**: PayloadCMS 3.0+ | Next.js 14/15 | Cloudflare (Pages, D1, R2)

## Quick Navigation

### 🎯 Core Essentials (Start Here)
| Skill | Description | Difficulty |
|-------|-------------|------------|
| [payload-fundamentals](core/payload-fundamentals.md) | PayloadCMS 3.0+ basics for Cloudflare | Beginner |
| [cloudflare-essentials](core/cloudflare-essentials.md) | Non-negotiable rules & constraints | Beginner |
| [nextjs-app-router](core/nextjs-app-router.md) | App Router patterns | Beginner |

### 📦 PayloadCMS
| Skill | Description | Difficulty |
|-------|-------------|------------|
| [collections](payload/collections.md) | Collection configs & D1 patterns | Intermediate |
| [globals](payload/globals.md) | Global documents & settings | Beginner |
| [hooks](payload/hooks.md) | Lifecycle hooks & transaction safety | Intermediate |
| [access-control](payload/access-control.md) | Security & RBAC patterns | Intermediate |
| [admin-ui](payload/admin-ui.md) | Custom admin components | Advanced |

### ☁️ Cloudflare
| Skill | Description | Difficulty |
|-------|-------------|------------|
| [d1-database](cloudflare/d1-database.md) | D1 SQLite configuration | Intermediate |
| [r2-storage](cloudflare/r2-storage.md) | R2 media storage | Intermediate |
| [workers-constraints](cloudflare/workers-constraints.md) | Edge runtime limitations | Intermediate |
| [bindings](cloudflare/bindings.md) | D1, R2, KV bindings setup | Intermediate |

### ⚡ Next.js
| Skill | Description | Difficulty |
|-------|-------------|------------|
| [server-components](nextjs/server-components.md) | RSC with Payload | Intermediate |
| [server-actions](nextjs/server-actions.md) | Form handling & mutations | Intermediate |
| [caching](nextjs/caching.md) | On-demand revalidation (no ISR) | Advanced |
| [routing](nextjs/routing.md) | Dynamic routes & params | Intermediate |

### 🔧 Patterns
| Skill | Description | Difficulty |
|-------|-------------|------------|
| [revalidation](patterns/revalidation.md) | Cache invalidation strategies | Advanced |
| [integration](patterns/integration.md) | Full stack patterns | Advanced |
| [typescript](patterns/typescript.md) | TypeScript best practices | Intermediate |

### 🚨 Troubleshooting
| Skill | Description | Difficulty |
|-------|-------------|------------|
| [cloudflare-errors](troubleshooting/cloudflare-errors.md) | Common deployment issues | Advanced |
| [payload-errors](troubleshooting/payload-errors.md) | Payload debugging | Advanced |
| [hook-loops](troubleshooting/hook-loops.md) | Infinite loop detection | Intermediate |

### 📋 Templates
| Skill | Description | Difficulty |
|-------|-------------|------------|
| [collection-template](templates/collection-template.md) | Collection boilerplate | Beginner |
| [hook-template](templates/hook-template.md) | Hook boilerplate | Intermediate |
| [access-template](templates/access-template.md) | Access control boilerplate | Intermediate |
| [api-route-template](templates/api-route-template.md) | API route boilerplate | Intermediate |
| [server-action-template](templates/server-action-template.md) | Server Action boilerplate | Intermediate |

---

## By Task

### Creating Content Types
1. [payload-fundamentals](core/payload-fundamentals.md)
2. [collections](payload/collections.md)
3. [collection-template](templates/collection-template.md)

### Setting Up Storage
1. [cloudflare-essentials](core/cloudflare-essentials.md)
2. [r2-storage](cloudflare/r2-storage.md)
3. [bindings](cloudflare/bindings.md)

### Implementing Caching
1. [caching](nextjs/caching.md)
2. [revalidation](patterns/revalidation.md)
3. [hooks](payload/hooks.md)

### Debugging Issues
1. [cloudflare-errors](troubleshooting/cloudflare-errors.md)
2. [payload-errors](troubleshooting/payload-errors.md)
3. [hook-loops](troubleshooting/hook-loops.md)

---

## Non-Negotiable Rules

❌ **NEVER**:
- Use MongoDB/PostgreSQL (D1 only)
- Use S3/Cloudinary (R2 only)
- Use ISR `revalidate: N` seconds
- Use `sharp` for images
- Use `middleware.ts`

✅ **ALWAYS**:
- Use `idType: 'uuid'`
- Use `revalidateTag`/`revalidatePath`
- Pass `req` to nested hook operations
- Set `overrideAccess: false` when passing `user`
- Check `context?.disableRevalidate` in hooks