# Next.js Cheatsheet — Interview Quick Revision

> One-page **Next.js interview cheatsheet** — App Router, RSC, rendering, caching, and deployment.

**Full Q&A:** [nextjs-interview-questions-and-answers.md](../nextjs-interview-questions-and-answers.md)

---

## Core Concepts

| Term | One line |
|------|----------|
| App Router | `app/` file-based routing (Next.js 13+) |
| RSC | Server Components — zero client JS by default |
| Client Component | `"use client"` — hooks, events |
| Route Handler | `route.ts` — API endpoints |
| Server Action | `"use server"` — server mutations from forms |

---

## Special Files

| File | Role |
|------|------|
| `page.tsx` | Route UI |
| `layout.tsx` | Shared wrapper (persists) |
| `loading.tsx` | Loading UI |
| `error.tsx` | Error boundary |
| `not-found.tsx` | 404 |
| `route.ts` | API |
| `middleware.ts` | Edge pre-request |

---

## Rendering

| Mode | Config |
|------|--------|
| SSG | default static fetch |
| SSR | `dynamic = "force-dynamic"` or `cache: "no-store"` |
| ISR | `revalidate: 60` or `export const revalidate = 60` |

---

## Fetch Cache

```tsx
fetch(url, { cache: "force-cache" });
fetch(url, { cache: "no-store" });
fetch(url, { next: { revalidate: 60, tags: ["x"] } });
revalidatePath("/path");
revalidateTag("x");
```

---

## Server vs Client

| Server | Client |
|--------|--------|
| async/await fetch | useState, useEffect |
| DB access | onClick, onChange |
| Secrets safe | window, localStorage |
| Default in app/ | `"use client"` |

---

## Navigation

```tsx
import Link from "next/link";
import { redirect, notFound } from "next/navigation";
import { useRouter } from "next/navigation"; // client
```

---

## Metadata

```tsx
export const metadata = { title: "..." };
export async function generateMetadata({ params }) { ... }
```

---

## Middleware

```tsx
export function middleware(req) {
  return NextResponse.redirect(...) | NextResponse.next();
}
export const config = { matcher: [...] };
```

---

## Env Vars

- `DATABASE_URL` — server only  
- `NEXT_PUBLIC_API` — exposed to browser  

---

## Deployment

- **Vercel** — zero-config  
- **Docker** — `output: "standalone"`  
- **Static** — `output: "export"` (no SSR)  

---

## Common Pitfalls

- Entire app `"use client"`  
- Secrets in `NEXT_PUBLIC_*`  
- Missing revalidation after mutations  
- Index keys in lists (React)  
- Heavy logic in middleware  

---

## Code Practice

| Level | Link |
|-------|------|
| Easy | [01-easy-code.md](../05-code-notes/01-easy-code.md) |
| Medium | [02-medium-code.md](../05-code-notes/02-medium-code.md) |
| Advanced | [03-advanced-code.md](../05-code-notes/03-advanced-code.md) |
