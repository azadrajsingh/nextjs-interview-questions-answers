# Next.js Easy Coding Interview Questions — Implementations

> Beginner **Next.js coding interview** patterns with App Router examples.

**Next:** [Medium code](02-medium-code.md)

---

## 1. Home Page

```tsx
// app/page.tsx
export default function HomePage() {
  return (
    <main>
      <h1>Welcome</h1>
      <p>Next.js App Router starter</p>
    </main>
  );
}
```

---

## 2. Root Layout with Nav

```tsx
// app/layout.tsx
import Link from "next/link";
import "./globals.css";

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>
        <nav>
          <Link href="/">Home</Link>
          <Link href="/about">About</Link>
        </nav>
        {children}
      </body>
    </html>
  );
}
```

---

## 3. Dynamic Route Page

```tsx
// app/blog/[slug]/page.tsx
export default async function BlogPost({
  params,
}: {
  params: Promise<{ slug: string }>;
}) {
  const { slug } = await params;
  return (
    <article>
      <h1>Post: {slug}</h1>
    </article>
  );
}
```

---

## 4. Optimized Image

```tsx
// app/about/page.tsx
import Image from "next/image";

export default function AboutPage() {
  return (
    <Image
      src="/team.jpg"
      alt="Our team"
      width={800}
      height={500}
      priority
    />
  );
}
```

---

## 5. Client Counter in Server Page

```tsx
// app/components/counter.tsx
"use client";
import { useState } from "react";

export function Counter() {
  const [n, setN] = useState(0);
  return <button onClick={() => setN(n + 1)}>Count: {n}</button>;
}

// app/page.tsx
import { Counter } from "./components/counter";

export default function HomePage() {
  return (
    <main>
      <h1>Home</h1>
      <Counter />
    </main>
  );
}
```

---

## 6. not-found Usage

```tsx
// app/products/[id]/page.tsx
import { notFound } from "next/navigation";

async function getProduct(id: string) {
  const res = await fetch(`https://api.example.com/products/${id}`);
  if (res.status === 404) return null;
  return res.json();
}

export default async function ProductPage({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  const product = await getProduct(id);
  if (!product) notFound();
  return <h1>{product.name}</h1>;
}
```

---

## Practice Without Looking

1. Nested layout for `/dashboard` with sidebar  
2. Link component nav with active route styling  
3. Server page + client theme toggle button  

**Next:** [02-medium-code.md](02-medium-code.md)
