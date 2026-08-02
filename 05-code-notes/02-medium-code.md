# Next.js Medium Coding Interview Questions — Implementations

> **Next.js App Router coding interview** — data fetching, API routes, Server Actions, metadata.

**Prev:** [Easy code](01-easy-code.md) · **Next:** [Advanced code](03-advanced-code.md)

---

## 1. Server Fetch with ISR

```tsx
// app/products/page.tsx
async function getProducts() {
  const res = await fetch("https://api.example.com/products", {
    next: { revalidate: 60 },
  });
  return res.json();
}

export default async function ProductsPage() {
  const products = await getProducts();
  return (
    <ul>
      {products.map((p: { id: string; name: string }) => (
        <li key={p.id}>{p.name}</li>
      ))}
    </ul>
  );
}
```

---

## 2. Route Handler CRUD

```tsx
// app/api/todos/route.ts
import { NextResponse } from "next/server";

let todos = [{ id: "1", title: "Learn Next.js" }];

export async function GET() {
  return NextResponse.json(todos);
}

export async function POST(request: Request) {
  const { title } = await request.json();
  const todo = { id: String(Date.now()), title };
  todos.push(todo);
  return NextResponse.json(todo, { status: 201 });
}
```

---

## 3. Server Action + Form

```tsx
// app/actions/todo.ts
"use server";
import { revalidatePath } from "next/cache";

export async function addTodo(formData: FormData) {
  const title = formData.get("title") as string;
  if (!title?.trim()) return { error: "Required" };
  await db.todo.create({ data: { title } });
  revalidatePath("/todos");
}

// app/todos/page.tsx
import { addTodo } from "../actions/todo";

export default function TodosPage() {
  return (
    <form action={addTodo}>
      <input name="title" placeholder="New todo" />
      <button type="submit">Add</button>
    </form>
  );
}
```

---

## 4. Dynamic Metadata

```tsx
// app/blog/[slug]/page.tsx
import type { Metadata } from "next";

async function getPost(slug: string) {
  const res = await fetch(`https://api.example.com/posts/${slug}`);
  return res.json();
}

export async function generateMetadata({
  params,
}: {
  params: Promise<{ slug: string }>;
}): Promise<Metadata> {
  const { slug } = await params;
  const post = await getPost(slug);
  return { title: post.title, description: post.excerpt };
}

export default async function PostPage({ params }: { params: Promise<{ slug: string }> }) {
  const { slug } = await params;
  const post = await getPost(slug);
  return <article><h1>{post.title}</h1></article>;
}
```

---

## 5. Middleware Auth Redirect

```tsx
// middleware.ts
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function middleware(request: NextRequest) {
  const token = request.cookies.get("token");
  if (!token && request.nextUrl.pathname.startsWith("/admin")) {
    return NextResponse.redirect(new URL("/login", request.url));
  }
  return NextResponse.next();
}

export const config = { matcher: ["/admin/:path*"] };
```

---

## 6. loading.tsx Skeleton

```tsx
// app/dashboard/loading.tsx
export default function Loading() {
  return (
    <div aria-busy="true">
      <div className="h-8 w-48 bg-gray-200 animate-pulse" />
      <div className="h-64 w-full bg-gray-100 animate-pulse mt-4" />
    </div>
  );
}
```

---

## Practice Without Looking

1. POST Route Handler with validation  
2. Server Action with useActionState for errors  
3. sitemap.ts from static route list  

**Next:** [03-advanced-code.md](03-advanced-code.md)
