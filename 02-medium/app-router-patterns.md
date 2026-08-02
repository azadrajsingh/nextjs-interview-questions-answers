# Next.js App Router Patterns Interview Questions — Medium Notes

> **Next.js App Router patterns** — loading, error, not-found, Suspense, and navigation UX.

**Related:** [Streaming & RSC (advanced)](../03-advanced/streaming-suspense-rsc.md) · [Full Q&A](../nextjs-interview-questions-and-answers.md)

---

## loading.tsx

Instant fallback UI while segment loads (wraps in Suspense automatically):

```tsx
// app/dashboard/loading.tsx
export default function Loading() {
  return <div className="skeleton">Loading dashboard...</div>;
}
```

Shows immediately on navigation; replaces with page when ready.

---

## error.tsx

Error boundary for route segment (must be Client Component):

```tsx
"use client";

export default function Error({ error, reset }: { error: Error; reset: () => void }) {
  return (
    <div>
      <h2>Something went wrong</h2>
      <button onClick={() => reset()}>Try again</button>
    </div>
  );
}
```

Catches errors in **child** segments, not same-level layout.

---

## not-found.tsx

```tsx
// app/not-found.tsx — global
export default function NotFound() {
  return <h1>404 — Page not found</h1>;
}

// Trigger programmatically
import { notFound } from "next/navigation";

export default async function Page({ params }) {
  const item = await getItem(params.id);
  if (!item) notFound();
  return <ItemView item={item} />;
}
```

---

## Suspense Boundaries

```tsx
import { Suspense } from "react";

export default function Page() {
  return (
    <div>
      <h1>Dashboard</h1>
      <Suspense fallback={<ChartSkeleton />}>
        <SlowChart />
      </Suspense>
      <Suspense fallback={<TableSkeleton />}>
        <SlowTable />
      </Suspense>
    </div>
  );
}
```

Stream parts independently — faster perceived load.

---

## Parallel Data + Suspense

Slow component async-fetches; fast parts render first:

```tsx
async function SlowReviews() {
  const reviews = await fetchReviews(); // slow
  return <ReviewList reviews={reviews} />;
}

export default function ProductPage() {
  return (
    <>
      <ProductInfo /> {/* fast */}
      <Suspense fallback={<Spinner />}>
        <SlowReviews />
      </Suspense>
    </>
  );
}
```

---

## useRouter (Client)

```tsx
"use client";
import { useRouter } from "next/navigation";

const router = useRouter();
router.push("/dashboard");
router.refresh(); // re-fetch server data
router.back();
```

App Router uses `next/navigation` (not `next/router` from Pages Router).

---

## Redirect

```tsx
import { redirect } from "next/navigation";

export default async function Page() {
  const session = await getSession();
  if (!session) redirect("/login");
  ...
}
```

Server-side redirect in Server Component or Server Action.

---

## Interview Talk Track

> "loading.tsx gives instant navigation feedback. error.tsx is a segment error boundary. I wrap slow server fetches in Suspense for streaming. notFound() handles missing resources with proper 404."

---

## Practice Drills

1. Dashboard with loading + error boundaries  
2. Product page streaming reviews via Suspense  
3. Protected page with redirect vs middleware — when each?  

**Next:** [rendering-ssr-ssg-isr.md](../03-advanced/rendering-ssr-ssg-isr.md)
