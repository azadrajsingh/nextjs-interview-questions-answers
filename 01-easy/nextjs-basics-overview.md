# Next.js Basics & Overview Interview Questions — Easy Notes

> Free **Next.js interview questions** on what Next.js is, how it compares to React, and core framework features.

**Related:** [File-based routing](file-based-routing.md) · [Full Q&A](../nextjs-interview-questions-and-answers.md)

---

## What is Next.js?

- **React framework** created by Vercel  
- Adds routing, rendering strategies, API layer, and production optimizations  
- Used for marketing sites, dashboards, e-commerce, and full-stack apps  

---

## Why Next.js Exists

| Problem (plain React SPA) | Next.js solution |
|---------------------------|------------------|
| SEO challenges | SSR / SSG / metadata |
| Slow first load | Server rendering + code splitting |
| Manual routing | File-based App Router |
| Image/font optimization | `next/image`, `next/font` |
| Backend in same repo | Route Handlers, Server Actions |

---

## Key Features

- **App Router** — `app/` directory (Next.js 13+)  
- **React Server Components** — server-first architecture  
- **Hybrid rendering** — static, dynamic, ISR per route  
- **Built-in optimizations** — fonts, images, scripts  
- **TypeScript** first-class support  

---

## Project Structure (App Router)

```
my-app/
  app/
    layout.tsx      # root layout
    page.tsx        # home route /
    about/
      page.tsx      # /about
  public/           # static assets
  next.config.ts
  package.json
```

---

## vs Create React App (CRA)

CRA is deprecated for new apps. Next.js provides routing, SSR, and build pipeline out of the box. CRA = client-only SPA.

---

## vs Vite + React

Vite is a fast bundler; you still add routing (React Router), SSR manually, etc. Next.js is opinionated full-stack framework.

---

## Interview Talk Track

> "Next.js is a production React framework with file-based routing, multiple rendering modes, and Server Components. I use App Router for new projects because it colocates data fetching on the server and reduces client JavaScript."

---

## Practice Drills

1. List 5 things Next.js adds on top of React  
2. Explain when you'd pick Next.js vs plain React SPA  
3. Sketch default App Router folder for `/`, `/blog`, `/blog/[slug]`  

**Next:** [file-based-routing.md](file-based-routing.md)
