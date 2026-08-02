# Next.js Route Handlers & Middleware Interview Questions — Medium Notes

> **Next.js API routes and middleware interview questions** — Route Handlers, edge middleware, and request interception.

**Related:** [Server Actions](server-actions-forms.md) · [Full Q&A](../nextjs-interview-questions-and-answers.md)

---

## Route Handlers (App Router)

```tsx
// app/api/users/route.ts
import { NextResponse } from "next/server";

export async function GET() {
  const users = await db.user.findMany();
  return NextResponse.json(users);
}

export async function POST(request: Request) {
  const body = await request.json();
  const user = await db.user.create({ data: body });
  return NextResponse.json(user, { status: 201 });
}
```

File: `route.ts` (not `page.tsx`). Export HTTP method functions.

---

## Dynamic Route Handlers

```
app/api/users/[id]/route.ts
```

```tsx
export async function GET(_req: Request, { params }: { params: { id: string } }) {
  const { id } = await params;
  const user = await db.user.findUnique({ where: { id } });
  return NextResponse.json(user);
}
```

---

## Route Handlers vs Server Actions

| Route Handlers | Server Actions |
|----------------|----------------|
| REST API, webhooks, mobile clients | Form mutations from your app |
| `GET/POST/...` exports | `"use server"` functions |
| External consumers | Colocated with UI |

---

## Middleware

Runs on **Edge** before request reaches route:

```tsx
// middleware.ts (project root)
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function middleware(request: NextRequest) {
  const token = request.cookies.get("session")?.value;
  if (!token && request.nextUrl.pathname.startsWith("/dashboard")) {
    return NextResponse.redirect(new URL("/login", request.url));
  }
  return NextResponse.next();
}

export const config = {
  matcher: ["/dashboard/:path*", "/api/protected/:path*"],
};
```

---

## Middleware Use Cases

- Authentication / authorization redirects  
- Geolocation routing  
- Bot detection, rate limiting (with edge KV)  
- Setting request headers  

---

## Middleware Limitations

- Edge runtime — no Node.js APIs (fs, some npm packages)  
- Keep fast — runs on every matched request  
- Cannot return response body for page render — redirect/rewrite/next  

---

## Rewrites & Redirects

```tsx
// next.config.ts
async redirects() {
  return [{ source: "/old", destination: "/new", permanent: true }];
}
```

Middleware `NextResponse.rewrite()` for A/B tests.

---

## Interview Talk Track

> "Route Handlers are my REST/webhook layer in app/api. Middleware runs at the edge for auth gates and redirects before the page renders. For in-app form posts I prefer Server Actions over bespoke API routes."

---

## Practice Drills

1. Protected `/dashboard` via middleware cookie check  
2. CRUD Route Handler for `/api/todos`  
3. Explain when middleware is wrong tool (heavy DB logic)  

**Next:** [server-actions-forms.md](server-actions-forms.md)
