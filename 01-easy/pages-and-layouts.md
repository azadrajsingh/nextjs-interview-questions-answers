# Next.js Pages & Layouts Interview Questions — Easy Notes

> **Next.js layout interview questions** — root layout, nested layouts, templates, and page components.

**Related:** [Link, Image & fonts](link-image-fonts.md) · [Full Q&A](../nextjs-interview-questions-and-answers.md)

---

## page.tsx

Renders UI for a route segment. Must be default export.

```tsx
// app/page.tsx
export default function HomePage() {
  return <main><h1>Welcome</h1></main>;
}
```

---

## layout.tsx

Wraps child routes; **preserves state** on navigation (sidebar stays mounted).

```tsx
// app/layout.tsx — root layout (required)
export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>
        <nav>...</nav>
        {children}
      </body>
    </html>
  );
}
```

```tsx
// app/dashboard/layout.tsx
export default function DashboardLayout({ children }: { children: React.ReactNode }) {
  return (
    <div className="flex">
      <Sidebar />
      <main>{children}</main>
    </div>
  );
}
```

---

## Layout vs Template

| layout.tsx | template.tsx |
|------------|----------------|
| Persists across navigation | Re-mounts on navigation |
| Shared chrome | Re-run enter animations, analytics |

Use template when you need fresh instance per visit.

---

## Nested Layouts

Each folder can have its own `layout.tsx`. Children inherit all parent layouts.

```
app/layout.tsx              → html, body
  app/dashboard/layout.tsx  → sidebar
    app/dashboard/page.tsx  → content
```

---

## Root Layout Requirements

- Must include `<html>` and `<body>`  
- Global CSS imported here  
- Fonts often configured here  

---

## Client Components in Layouts

Layouts are Server Components by default. Import Client Components (e.g. theme toggle) as children.

```tsx
import { ThemeProvider } from "./theme-provider"; // "use client"

export default function RootLayout({ children }) {
  return (
    <html>
      <body>
        <ThemeProvider>{children}</ThemeProvider>
      </body>
    </html>
  );
}
```

---

## Interview Talk Track

> "Layouts wrap segments and don't remount on client navigation — good for nav and sidebars. Pages are leaf UI. Root layout is required and owns html/body tags."

---

## Practice Drills

1. Build nested layout: marketing vs dashboard with different sidebars  
2. Explain when to use template instead of layout  
3. Show root layout with global CSS + font  

**Next:** [link-image-fonts.md](link-image-fonts.md)
