# Next.js Advanced Coding Interview Questions — Implementations

> **Advanced Next.js coding interview** — ISR revalidation, auth, Suspense streaming, cache tags.

**Prev:** [Medium code](02-medium-code.md) · **Next:** [Code cheatsheet](code-cheatsheet.md)

---

## 1. On-Demand Revalidation Webhook

```tsx
// app/api/revalidate/route.ts
import { revalidateTag } from "next/cache";
import { NextRequest, NextResponse } from "next/server";

export async function POST(request: NextRequest) {
  const secret = request.nextUrl.searchParams.get("secret");
  if (secret !== process.env.REVALIDATE_SECRET) {
    return NextResponse.json({ message: "Invalid" }, { status: 401 });
  }
  const { tag } = await request.json();
  revalidateTag(tag);
  return NextResponse.json({ revalidated: true });
}

// Fetch with tag
fetch(url, { next: { tags: ["posts"] } });
```

---

## 2. Suspense Streaming Page

```tsx
// app/dashboard/page.tsx
import { Suspense } from "react";

async function SlowStats() {
  await new Promise(r => setTimeout(r, 2000));
  const stats = await fetchStats();
  return <StatsPanel data={stats} />;
}

export default function DashboardPage() {
  return (
    <div>
      <h1>Dashboard</h1>
      <QuickSummary />
      <Suspense fallback={<StatsSkeleton />}>
        <SlowStats />
      </Suspense>
    </div>
  );
}
```

---

## 3. generateStaticParams + ISR

```tsx
// app/products/[slug]/page.tsx
export const revalidate = 3600;

export async function generateStaticParams() {
  const products = await fetch("https://api.example.com/products").then(r => r.json());
  return products.map((p: { slug: string }) => ({ slug: p.slug }));
}

export default async function ProductPage({ params }: { params: Promise<{ slug: string }> }) {
  const { slug } = await params;
  const product = await fetch(`https://api.example.com/products/${slug}`, {
    next: { revalidate: 3600, tags: [`product-${slug}`] },
  }).then(r => r.json());
  return <ProductDetail product={product} />;
}
```

---

## 4. Protected Server Action

```tsx
"use server";
import { auth } from "@/auth";
import { revalidatePath } from "next/cache";

export async function deletePost(postId: string) {
  const session = await auth();
  if (!session?.user?.id) throw new Error("Unauthorized");

  const post = await db.post.findUnique({ where: { id: postId } });
  if (post?.authorId !== session.user.id) throw new Error("Forbidden");

  await db.post.delete({ where: { id: postId } });
  revalidatePath("/blog");
}
```

---

## 5. unstable_cache for DB Query

```tsx
import { unstable_cache } from "next/cache";

const getPopularPosts = unstable_cache(
  async () => db.post.findMany({ orderBy: { views: "desc" }, take: 10 }),
  ["popular-posts"],
  { revalidate: 300, tags: ["posts"] }
);

export default async function PopularPage() {
  const posts = await getPopularPosts();
  return <PostList posts={posts} />;
}
```

---

## 6. Parallel Routes Sketch (Modal)

```tsx
// app/@modal/(.)photo/[id]/page.tsx — intercepting route
import { Modal } from "@/components/modal";
import Photo from "@/app/photo/[id]/page";

export default function PhotoModal({ params }: { params: Promise<{ id: string }> }) {
  return (
    <Modal>
      <Photo params={params} />
    </Modal>
  );
}
```

Senior-level: parallel + intercepting routes for photo lightbox.

---

## Practice Without Looking

1. Webhook revalidateTag + secret validation  
2. Dashboard with 2 Suspense boundaries  
3. Auth-guarded Server Action with role check  

**Next:** [code-cheatsheet.md](code-cheatsheet.md)
