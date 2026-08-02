# Next.js Code Notes Cheatsheet — Quick Snippets

> One-page **Next.js coding interview** snippet reference.

---

## Page & Layout

```tsx
// app/page.tsx
export default function Page() { return <main>...</main>; }

// app/layout.tsx
export default function Layout({ children }: { children: React.ReactNode }) {
  return <html><body>{children}</body></html>;
}
```

## Client Component

```tsx
"use client";
import { useState } from "react";
```

## Dynamic Route

```tsx
// app/[slug]/page.tsx
export default async function Page({ params }: { params: Promise<{ slug: string }> }) {
  const { slug } = await params;
}
```

## Fetch & Cache

```tsx
fetch(url, { cache: "force-cache" });
fetch(url, { cache: "no-store" });
fetch(url, { next: { revalidate: 60 } });
fetch(url, { next: { tags: ["posts"] } });
export const dynamic = "force-dynamic";
export const revalidate = 3600;
```

## Revalidate

```tsx
import { revalidatePath, revalidateTag } from "next/cache";
revalidatePath("/blog");
revalidateTag("posts");
```

## Server Action

```tsx
"use server";
export async function action(formData: FormData) { ... }

<form action={action}>...</form>
```

## Route Handler

```tsx
// app/api/route.ts
export async function GET() { return Response.json({ ok: true }); }
export async function POST(req: Request) { const body = await req.json(); }
```

## Middleware

```tsx
export function middleware(req: NextRequest) {
  return NextResponse.next(); // or redirect
}
export const config = { matcher: ["/dashboard/:path*"] };
```

## Navigation

```tsx
import Link from "next/link";
import { redirect, notFound } from "next/navigation";
import { useRouter } from "next/navigation"; // client
```

## Metadata

```tsx
export const metadata = { title: "Page" };
export async function generateMetadata({ params }) { return { title: "..." }; }
```

## Suspense

```tsx
<Suspense fallback={<Skeleton />}><SlowComponent /></Suspense>
```

**Full notes:** [01-easy-code.md](01-easy-code.md) · [02-medium-code.md](02-medium-code.md) · [03-advanced-code.md](03-advanced-code.md)
