# Next.js Streaming, Suspense & RSC Interview Questions — Advanced Notes

> **React Server Components deep dive** — streaming HTML, RSC payload, and Suspense boundaries in Next.js.

**Related:** [App Router patterns](../02-medium/app-router-patterns.md) · [Full Q&A](../nextjs-interview-questions-and-answers.md)

---

## What Streams?

On navigation, Next.js can send HTML in **chunks** as Server Components resolve — user sees shell + loading states immediately.

---

## Suspense + Streaming Flow

```
1. Request /dashboard
2. Send static shell + loading.tsx skeletons immediately
3. Slow async component resolves → stream HTML chunk
4. Client hydrates interactive islands ("use client")
```

---

## RSC Payload

Server Components serialize to a special format (Flight protocol) — not HTML alone. Client receives:
- HTML for initial paint  
- RSC payload for client router updates  

**Benefit:** Server-only code (DB queries) never ships to browser.

---

## Nested Suspense

```tsx
export default function Page() {
  return (
    <Suspense fallback={<HeaderSkeleton />}>
      <Header />
      <Suspense fallback={<FeedSkeleton />}>
        <Feed />
      </Suspense>
    </Suspense>
  );
}
```

Finer boundaries → faster meaningful paint.

---

## Client Hydration Islands

Only Client Components hydrate. Server Components render to HTML/RSC — zero client JS for those trees.

```
Server Page
  ├── Server List (no hydration)
  └── Client LikeButton (hydrates)
```

---

## loading.tsx vs Suspense

- `loading.tsx` — file convention, auto-wraps `page.tsx`  
- `<Suspense>` — manual boundary inside page/layout  

Both enable streaming.

---

## Error Boundaries + Streaming

`error.tsx` catches errors in streamed segments without crashing entire page.

---

## use() Hook (React 19+)

Read promise in render (Client or Server with Suspense):

```tsx
import { use } from "react";

function Comments({ commentsPromise }) {
  const comments = use(commentsPromise);
  return <ul>...</ul>;
}

// Parent passes promise, wraps in Suspense
<Suspense fallback={<Spinner />}>
  <Comments commentsPromise={getComments()} />
</Suspense>
```

---

## Anti-Patterns

- One giant async page with no Suspense → slow TTFB for everything  
- Marking entire app `"use client"` → defeats Next.js benefits  
- Fetching in Client Component what Server could do  

---

## Interview Talk Track

> "Streaming sends the UI shell first and fills in async segments via Suspense. RSC keeps server logic off the client bundle. I place Suspense boundaries around slow data dependencies, not around the whole page."

---

## Practice Drills

1. Page with two Suspense boundaries at different speeds  
2. Explain RSC vs SSR HTML-only  
3. Identify unnecessary "use client" in a sample tree  

**Next:** [deployment-production.md](deployment-production.md)
