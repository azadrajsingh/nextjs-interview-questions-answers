# Next.js Metadata & SEO Interview Questions — Medium Notes

> **Next.js SEO interview questions** — Metadata API, Open Graph, sitemaps, and robots.

**Related:** [App Router patterns](app-router-patterns.md) · [Full Q&A](../nextjs-interview-questions-and-answers.md)

---

## Static Metadata

```tsx
// app/about/page.tsx
import type { Metadata } from "next";

export const metadata: Metadata = {
  title: "About Us",
  description: "Learn about our company",
  openGraph: {
    title: "About Us",
    description: "Learn about our company",
    images: ["/og-about.jpg"],
  },
};

export default function AboutPage() { ... }
```

---

## Dynamic Metadata

```tsx
export async function generateMetadata({ params }): Promise<Metadata> {
  const { slug } = await params;
  const post = await getPost(slug);
  return {
    title: post.title,
    description: post.excerpt,
    openGraph: { images: [post.coverImage] },
  };
}
```

---

## Root Layout Metadata

```tsx
// app/layout.tsx
export const metadata: Metadata = {
  metadataBase: new URL("https://example.com"),
  title: { default: "My App", template: "%s | My App" },
  description: "Default description",
};
```

`metadataBase` resolves relative OG image URLs.

---

## Title Template

Child page `title: "Blog"` → `"Blog | My App"` with template in root.

---

## robots.txt & sitemap

```tsx
// app/robots.ts
export default function robots() {
  return {
    rules: { userAgent: "*", allow: "/", disallow: "/private/" },
    sitemap: "https://example.com/sitemap.xml",
  };
}

// app/sitemap.ts
export default async function sitemap() {
  const posts = await getPosts();
  return [
    { url: "https://example.com", lastModified: new Date() },
    ...posts.map(p => ({ url: `https://example.com/blog/${p.slug}`, lastModified: p.updatedAt })),
  ];
}
```

---

## SEO Advantages of Next.js

- Server-rendered HTML for crawlers  
- Per-route metadata  
- Automatic sitemap/robots generation  
- Fast LCP with Image + font optimization  

---

## Structured Data (JSON-LD)

```tsx
export default function ProductPage({ product }) {
  const jsonLd = {
    "@context": "https://schema.org",
    "@type": "Product",
    name: product.name,
  };
  return (
    <>
      <script
        type="application/ld+json"
        dangerouslySetInnerHTML={{ __html: JSON.stringify(jsonLd) }}
      />
      ...
    </>
  );
}
```

---

## Interview Talk Track

> "I use static metadata for fixed pages and generateMetadata for dynamic routes like blog posts. metadataBase and OG tags matter for social sharing. sitemap.ts and robots.ts keep SEO maintainable."

---

## Practice Drills

1. Dynamic metadata for `/blog/[slug]`  
2. Configure title template in root layout  
3. Generate sitemap from DB posts  

**Next:** [app-router-patterns.md](app-router-patterns.md)
