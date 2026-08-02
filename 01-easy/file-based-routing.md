# Next.js File-Based Routing Interview Questions — Easy Notes

> **Next.js routing interview questions** — App Router conventions, dynamic segments, and route groups.

**Related:** [Pages & layouts](pages-and-layouts.md) · [Full Q&A](../nextjs-interview-questions-and-answers.md)

---

## App Router Convention

Folders define URL structure; special files define UI:

| File | Purpose |
|------|---------|
| `page.tsx` | Unique UI for a route (required to be public) |
| `layout.tsx` | Shared UI wrapper (persists on navigation) |
| `loading.tsx` | Instant loading UI (Suspense) |
| `error.tsx` | Error boundary for segment |
| `not-found.tsx` | 404 UI |
| `route.ts` | API / Route Handler |

---

## Static Routes

```
app/
  page.tsx           → /
  about/page.tsx     → /about
  blog/page.tsx      → /blog
```

---

## Dynamic Segments

```
app/blog/[slug]/page.tsx     → /blog/hello-world
app/shop/[...slug]/page.tsx  → catch-all
app/docs/[[...slug]]/page.tsx → optional catch-all
```

```tsx
// app/blog/[slug]/page.tsx
export default async function Post({ params }: { params: { slug: string } }) {
  const { slug } = await params; // Next.js 15+: params is Promise
  return <h1>{slug}</h1>;
}
```

---

## Route Groups `(folder)`

Organize without affecting URL:

```
app/
  (marketing)/
    about/page.tsx    → /about
    pricing/page.tsx  → /pricing
  (dashboard)/
    settings/page.tsx → /settings
```

Different layouts per group possible.

---

## Parallel Routes `@slot`

Advanced — multiple pages in same layout (modals, split views). Interview at senior level.

---

## Pages Router (Legacy Awareness)

```
pages/
  index.js          → /
  about.js          → /about
  blog/[slug].js    → /blog/:slug
  api/users.js      → /api/users
```

Know for legacy codebases; build new with App Router.

---

## Interview Talk Track

> "In App Router, folders map to URL segments and page.tsx makes a route public. Dynamic [slug] folders handle params. Route groups organize code without changing URLs."

---

## Practice Drills

1. Map folder structure for `/products`, `/products/[id]`, `/products/[id]/reviews`  
2. Explain difference between `[...slug]` and `[[...slug]]`  
3. Name special files: loading, error, not-found  

**Next:** [pages-and-layouts.md](pages-and-layouts.md)
