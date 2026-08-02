# Next.js Production Patterns — Interview Notes

> Patterns commonly used in production Next.js apps.

**Related:** [Deployment (advanced)](../03-advanced/deployment-production.md) · [Code notes](../05-code-notes/)

---

## Feature Folder Structure

```
src/
  app/                    # routes only (thin)
  components/
    ui/
    features/
  lib/
    db.ts
    auth.ts
  actions/                # Server Actions
  types/
```

Keep `page.tsx` thin — fetch + compose components.

---

## Server-First Data Layer

```tsx
// lib/data/users.ts
import { cache } from "react";

export const getUser = cache(async (id: string) => {
  return db.user.findUnique({ where: { id } });
});
```

`cache()` dedupes within request (Request Memoization).

---

## Colocate Actions with Features

```
features/todos/
  actions.ts      # "use server"
  todo-list.tsx
  todo-form.tsx
```

---

## Environment Separation

| File | Use |
|------|-----|
| `.env.local` | Local secrets (gitignored) |
| `.env.development` | Dev defaults |
| `.env.production` | Production (or platform UI) |

Never commit secrets. Audit `NEXT_PUBLIC_*`.

---

## Error Monitoring

```tsx
// app/error.tsx
"use client";
import { useEffect } from "react";

export default function Error({ error }: { error: Error }) {
  useEffect(() => { logToSentry(error); }, [error]);
  return <h2>Something went wrong</h2>;
}
```

---

## Rate Limiting API Routes

Use `@upstash/ratelimit` or edge KV in middleware/Route Handlers for public APIs.

---

## CMS Integration Pattern

```
CMS webhook → POST /api/revalidate → revalidateTag('posts')
```

ISR + on-demand revalidation for content sites.

---

## Testing Strategy

| Layer | Tool |
|-------|------|
| Unit | Vitest/Jest |
| Components | React Testing Library |
| E2E | Playwright |
| API | Supertest / fetch in tests |

Test Server Actions as async functions with mocked DB.

---

## Interview One-Liner

> "Production Next.js is server-first: thin pages, cached data layer, Server Actions for mutations, middleware for auth gates, and tag-based revalidation for CMS content."
