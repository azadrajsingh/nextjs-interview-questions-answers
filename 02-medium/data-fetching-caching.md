# Next.js Data Fetching & Caching Interview Questions — Medium Notes

> **Next.js data fetching interview questions** — fetch in Server Components, cache options, and revalidation.

**Related:** [Rendering SSR/SSG/ISR](../03-advanced/rendering-ssr-ssg-isr.md) · [Full Q&A](../nextjs-interview-questions-and-answers.md)

---

## Fetch in Server Components

```tsx
async function getProducts() {
  const res = await fetch("https://api.example.com/products");
  if (!res.ok) throw new Error("Failed");
  return res.json();
}

export default async function ProductsPage() {
  const products = await getProducts();
  return <ProductList items={products} />;
}
```

No `useEffect` needed — async Server Component.

---

## Extended fetch Options

```tsx
// Static — cached indefinitely (default in production)
fetch(url, { cache: "force-cache" });

// Dynamic — no cache
fetch(url, { cache: "no-store" });

// ISR — revalidate every 60 seconds
fetch(url, { next: { revalidate: 60 } });

// Tag-based revalidation
fetch(url, { next: { tags: ["products"] } });
```

---

## Route Segment Config

```tsx
// app/dashboard/page.tsx
export const dynamic = "force-dynamic";  // always SSR
export const revalidate = 3600;          // ISR every hour
export const fetchCache = "default-no-store";
```

---

## Parallel Data Fetching

```tsx
export default async function Page() {
  const [users, posts] = await Promise.all([getUsers(), getPosts()]);
  return <Dashboard users={users} posts={posts} />;
}
```

Avoid waterfall: start fetches early, await together.

---

## Direct DB Access

Server Components can query DB directly (no API hop):

```tsx
import { db } from "@/lib/db";

export default async function Page() {
  const items = await db.item.findMany();
  return <List items={items} />;
}
```

---

## Client-Side Fetching

When you need hooks, polling, or user-triggered refetch:

```tsx
"use client";
import useSWR from "swr";

export function LivePrice() {
  const { data } = useSWR("/api/price", fetcher, { refreshInterval: 5000 });
  return <span>{data?.price}</span>;
}
```

Or TanStack Query in Client Components.

---

## Revalidation APIs

```tsx
import { revalidatePath, revalidateTag } from "next/cache";

// After mutation
revalidatePath("/products");
revalidateTag("products");
```

Used in Server Actions and Route Handlers.

---

## Interview Talk Track

> "In App Router I fetch in Server Components with extended fetch options. Static by default, no-store for dynamic, revalidate for ISR. After mutations I call revalidatePath or revalidateTag. Client fetch is for interactive real-time UI."

---

## Practice Drills

1. Page with ISR revalidate 30s  
2. Explain fetch waterfall and fix with Promise.all  
3. When to use no-store vs revalidate  

**Next:** [route-handlers-middleware.md](route-handlers-middleware.md)
