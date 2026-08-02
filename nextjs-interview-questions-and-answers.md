# Next.js Interview Questions and Answers

> Complete **Next.js interview questions with answers** for students and engineers — App Router, Server Components, data fetching, caching, middleware, and deployment.

**Related:** [Code notes](05-code-notes/) · [Cheatsheet](07-cheatsheets/nextjs-cheatsheet.md) · [Navigation](NAVIGATION.md)

---

## Conceptual Questions

### Q1: What is Next.js?

**Answer:** A **React framework** for production apps with file-based routing, server rendering, built-in optimization (`Image`, `Font`), API routes, and deployment tooling (especially Vercel).

---

### Q2: Next.js vs React?

| React | Next.js |
|-------|---------|
| UI library | Full-stack framework on React |
| Client-focused SPA by default | SSR, SSG, ISR, RSC built-in |
| Manual routing setup | File-based App/Pages Router |

---

### Q3: App Router vs Pages Router?

**App Router** (Next.js 13+): `app/` directory, React Server Components, layouts, nested routing, Server Actions.

**Pages Router** (legacy): `pages/` directory, `getStaticProps`, `getServerSideProps`, `_app.js`, `_document.js`.

Modern interviews focus on **App Router**.

---

### Q4: Server Component vs Client Component?

| Server Component | Client Component |
|------------------|------------------|
| Default in App Router | `"use client"` directive |
| Runs on server only | Runs in browser |
| Can fetch DB/API directly | Uses hooks, browser APIs, events |
| No `useState`/`useEffect` | Full React client features |
| Smaller JS bundle | Ships JS to client |

---

### Q5: What is SSR?

**Server-Side Rendering** — HTML generated per request on the server. Fresh data; higher TTFB vs static. In App Router: dynamic rendering (no static cache).

---

### Q6: What is SSG?

**Static Site Generation** — HTML built at **build time**. Fast CDN delivery; stale until rebuild. App Router: static pages with default fetch cache.

---

### Q7: What is ISR?

**Incremental Static Regeneration** — static pages revalidated on interval or on-demand after first request. `revalidate: 60` in fetch options or `export const revalidate = 60`.

---

### Q8: How does data fetching work in App Router?

Server Components can `await fetch()` directly. Next.js extends `fetch` with caching and revalidation options. Client Components fetch in `useEffect` or use TanStack Query / SWR.

---

### Q9: What is middleware?

Code running **before** a request completes — at the edge. Used for auth checks, redirects, headers, A/B tests. File: `middleware.ts` at project root.

---

### Q10: What are Server Actions?

Async functions marked `"use server"` that run on the server — called from forms or client components. Replace many API routes for mutations.

---

### Q11: What is `next/image`?

Optimized image component — lazy loading, responsive sizes, modern formats (WebP/AVIF), prevents layout shift.

---

### Q12: What is `next/link`?

Client-side navigation with prefetching for routes in viewport. Replaces `<a>` for internal links.

---

### Q13: How does caching work in Next.js 14+?

Multiple caches: Request Memoization, Data Cache, Full Route Cache, Router Cache. Control via `fetch` options, `revalidateTag`, `revalidatePath`, `dynamic = 'force-dynamic'`.

---

### Q14: Route Handlers vs API Routes?

**Route Handlers** — `app/api/.../route.ts` with `GET`, `POST` exports (App Router).

**API Routes** — `pages/api/...` (Pages Router legacy).

---

### Q15: How do you deploy Next.js?

Common: **Vercel** (zero-config). Also Docker, Node server (`next start`), static export (`output: 'export'`) for fully static sites.

---

## Code Practice Track

| Level | File |
|-------|------|
| Easy | [01-easy-code.md](05-code-notes/01-easy-code.md) |
| Medium | [02-medium-code.md](05-code-notes/02-medium-code.md) |
| Advanced | [03-advanced-code.md](05-code-notes/03-advanced-code.md) |
