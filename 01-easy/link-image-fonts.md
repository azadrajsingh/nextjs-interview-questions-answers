# Next.js Link, Image & Fonts Interview Questions — Easy Notes

> **Next.js Link and Image interview questions** — navigation, image optimization, and font loading.

**Related:** [Client vs Server Components](client-server-components-intro.md) · [Full Q&A](../nextjs-interview-questions-and-answers.md)

---

## next/link

Client-side navigation with **prefetching** (production).

```tsx
import Link from "next/link";

<Link href="/about">About</Link>
<Link href="/blog/my-post" prefetch={false}>Post</Link>
```

**Use for internal routes.** External links use `<a target="_blank" rel="noopener noreferrer">`.

---

## Link vs `<a>`

| `<a>` | `<Link>` |
|-------|----------|
| Full page reload | Client-side transition |
| No prefetch | Prefetches in viewport |
| Any URL | Internal app routes |

---

## next/image

Automatic optimization — resize, WebP/AVIF, lazy load, blur placeholder.

```tsx
import Image from "next/image";

<Image
  src="/hero.jpg"
  alt="Hero banner"
  width={1200}
  height={630}
  priority // above-the-fold, disable lazy
/>
```

**Remote images** — configure in `next.config.ts`:

```ts
const nextConfig = {
  images: {
    remotePatterns: [{ protocol: "https", hostname: "cdn.example.com" }],
  },
};
```

---

## Image Interview Points

- Always provide `width`/`height` or `fill` to prevent CLS  
- `priority` for LCP image  
- `placeholder="blur"` with `blurDataURL`  
- Static import auto-provides dimensions  

---

## next/font

Self-host fonts, zero layout shift:

```tsx
import { Inter } from "next/font/google";

const inter = Inter({ subsets: ["latin"], variable: "--font-inter" });

export default function RootLayout({ children }) {
  return (
    <html className={inter.variable}>
      <body className={inter.className}>{children}</body>
    </html>
  );
}
```

No external Google Fonts request at runtime — bundled at build.

---

## public/ Folder

Static files served at `/`:

```
public/logo.png  →  /logo.png
```

Don't put optimized images that need `next/image` processing in public if you want automatic optimization (local src works with Image).

---

## Interview Talk Track

> "Link enables SPA-style navigation with prefetch. Image component optimizes LCP and prevents layout shift. next/font eliminates FOUT and external font requests."

---

## Practice Drills

1. Replace `<a>` nav with Link + active state  
2. Configure remote Image domain in next.config  
3. Add Google font via next/font in root layout  

**Next:** [client-server-components-intro.md](client-server-components-intro.md)
