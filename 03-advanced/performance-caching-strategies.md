# Next.js Performance & Caching Strategies Interview Questions — Advanced Notes

> **Next.js performance interview questions** — caching layers, Partial Prerendering, and optimization tactics.

**Related:** [SSR/SSG/ISR](rendering-ssr-ssg-isr.md) · [Full Q&A](../nextjs-interview-questions-and-answers.md)

---

## Four Caching Layers (Next.js 14+)

| Cache | Scope | Purpose |
|-------|-------|---------|
| Request Memoization | Per request | Dedupe identical fetch in one render |
| Data Cache | Persistent | Store fetch results across requests |
| Full Route Cache | Persistent | Static HTML + RSC payload per route |
| Router Cache | Client session | Instant back/forward navigation |

---

## Controlling Data Cache

```tsx
fetch(url, { cache: "force-cache" });     // default static
fetch(url, { cache: "no-store" });        // always fresh
fetch(url, { next: { revalidate: 3600 } }); // ISR
fetch(url, { next: { tags: ["users"] } });  // tag invalidation
```

---

## Opt Out of Caching

```tsx
export const dynamic = "force-dynamic";
export const fetchCache = "force-no-store";
export const revalidate = 0;
```

Use sparingly — defeats static benefits.

---

## unstable_cache (Server)

Cache non-fetch async work:

```tsx
import { unstable_cache } from "next/cache";

const getCachedUser = unstable_cache(
  async (id: string) => db.user.findUnique({ where: { id } }),
  ["user"],
  { revalidate: 60, tags: ["users"] }
);
```

---

## Partial Prerendering (PPR)

Experimental: static shell streams immediately; dynamic holes fill in async.

```tsx
// next.config.ts
experimental: { ppr: true }
```

Combines SSG speed with dynamic personalization — senior interview topic.

---

## Bundle Optimization

- Default Server Components → less client JS  
- `dynamic(() => import('./Heavy'), { ssr: false })` for client-only widgets  
- Analyze: `@next/bundle-analyzer`  
- Tree-shake imports (`import { Button } from '@/components/ui/button'`)  

---

## Image & Font (Recap)

- LCP image: `priority` on `next/image`  
- Self-host fonts with `next/font`  
- Avoid layout shift with explicit dimensions  

---

## Database & Connection Pooling

Serverless: use connection pooler (PgBouncer, Prisma Accelerate) — avoid connection exhaustion on cold starts.

---

## Interview Talk Track

> "Next.js has multiple cache layers — I match fetch options to freshness needs. Request memoization dedupes within a render; tags enable surgical invalidation. I measure with Lighthouse and React DevTools before optimizing bundles."

---

## Practice Drills

1. Diagram four cache layers from memory  
2. Cache DB query with unstable_cache + revalidateTag  
3. Explain when force-dynamic is justified  

**Next:** [authentication-patterns.md](authentication-patterns.md)
