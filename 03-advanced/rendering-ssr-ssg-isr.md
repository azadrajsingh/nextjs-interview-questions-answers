# Next.js SSR, SSG & ISR Interview Questions — Advanced Notes

> **Next.js rendering interview questions** — SSR, SSG, ISR, CSR, and choosing the right strategy.

**Related:** [Performance & caching](performance-caching-strategies.md) · [Full Q&A](../nextjs-interview-questions-and-answers.md)

---

## Rendering Modes Overview

| Mode | When HTML built | Freshness | Speed |
|------|-----------------|-----------|-------|
| **SSG** | Build time | Stale until rebuild | Fastest (CDN) |
| **ISR** | Build + revalidate | Periodic/on-demand | Fast + fresh |
| **SSR** | Per request | Always fresh | Slower TTFB |
| **CSR** | Client (browser) | Client fetch | Slow SEO/first paint |

---

## SSG (Static)

Default for pages with static data:

```tsx
// Cached fetch → static at build
export default async function Page() {
  const data = await fetch("https://api.example.com/posts", { cache: "force-cache" });
  ...
}
```

Output: HTML + RSC payload pre-rendered at build.

---

## SSR (Dynamic)

HTML generated on **each request**:

```tsx
export const dynamic = "force-dynamic";

// or
fetch(url, { cache: "no-store" });
```

Use: personalized dashboards, auth-gated content, real-time data.

---

## ISR (Incremental Static Regeneration)

Static page + background revalidation:

```tsx
export const revalidate = 60; // seconds

// or per-fetch
fetch(url, { next: { revalidate: 60 } });
```

First visitor after expiry triggers rebuild; others get stale-while-revalidate.

---

## On-Demand Revalidation

```tsx
import { revalidatePath, revalidateTag } from "next/cache";

revalidatePath("/blog/my-post");
revalidateTag("posts");
```

CMS webhook → revalidate specific pages without full rebuild.

---

## Pages Router Mapping (Legacy)

| Pages Router | App Router equivalent |
|--------------|----------------------|
| `getStaticProps` | static fetch / `generateStaticParams` |
| `getServerSideProps` | dynamic fetch / `force-dynamic` |
| `revalidate` in getStaticProps | `export const revalidate` |

---

## generateStaticParams

Pre-render dynamic routes at build:

```tsx
export async function generateStaticParams() {
  const posts = await getPosts();
  return posts.map(p => ({ slug: p.slug }));
}

export default async function Page({ params }) { ... }
```

Unlisted params: dynamic on first request (ISR) or 404 depending on config.

---

## Decision Guide

| Content type | Strategy |
|--------------|----------|
| Marketing, docs | SSG |
| Blog with CMS updates | ISR |
| User dashboard | SSR or CSR + auth |
| E-commerce catalog | ISR + on-demand |
| Admin analytics | SSR / CSR |

---

## Interview Talk Track

> "SSG for static marketing, ISR for content that changes occasionally, SSR when every request needs fresh personalized data. I control this via fetch cache options, segment config, and revalidatePath after CMS updates."

---

## Practice Drills

1. Blog with ISR 300s + webhook revalidateTag  
2. Compare TTFB: static vs SSR same page  
3. generateStaticParams for 100 product slugs  

**Next:** [performance-caching-strategies.md](performance-caching-strategies.md)
