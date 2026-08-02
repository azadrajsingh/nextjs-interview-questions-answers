# Next.js Authentication Patterns Interview Questions — Advanced Notes

> **Next.js auth interview questions** — middleware, sessions, Auth.js (NextAuth), and protecting routes.

**Related:** [Route handlers & middleware](../02-medium/route-handlers-middleware.md) · [Full Q&A](../nextjs-interview-questions-and-answers.md)

---

## Auth Layers in Next.js

1. **Middleware** — gate routes before render (cookie/JWT check)  
2. **Server Component** — verify session, redirect  
3. **Server Action / Route Handler** — authorize mutations  
4. **Client** — UI state only (never trust alone)  

---

## Middleware Auth Pattern

```tsx
// middleware.ts
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function middleware(request: NextRequest) {
  const session = request.cookies.get("session")?.value;
  const isAuthPage = request.nextUrl.pathname.startsWith("/login");

  if (!session && request.nextUrl.pathname.startsWith("/dashboard")) {
    return NextResponse.redirect(new URL("/login", request.url));
  }
  if (session && isAuthPage) {
    return NextResponse.redirect(new URL("/dashboard", request.url));
  }
  return NextResponse.next();
}
```

Fast redirect; don't decode heavy JWT logic here if avoidable.

---

## Server Component Check

```tsx
import { redirect } from "next/navigation";
import { getSession } from "@/lib/auth";

export default async function DashboardPage() {
  const session = await getSession();
  if (!session) redirect("/login");
  return <Dashboard user={session.user} />;
}
```

Authoritative check — middleware can be bypassed in edge cases.

---

## Auth.js (NextAuth v5)

Popular solution for OAuth + credentials:

```tsx
// auth.ts
import NextAuth from "next-auth";
import GitHub from "next-auth/providers/github";

export const { handlers, auth, signIn, signOut } = NextAuth({
  providers: [GitHub],
});

// app/api/auth/[...nextauth]/route.ts
export const { GET, POST } = handlers;
```

```tsx
const session = await auth();
```

---

## Session Strategies

| Strategy | Storage | Use |
|----------|---------|-----|
| JWT | Cookie (stateless) | Serverless, edge |
| Database session | Cookie + DB | Revocable sessions |
| External (Clerk, Auth0) | Vendor SDK | Faster setup |

---

## Protecting Server Actions

```tsx
"use server";
import { auth } from "@/auth";

export async function deletePost(id: string) {
  const session = await auth();
  if (!session?.user) throw new Error("Unauthorized");
  await db.post.delete({ where: { id, authorId: session.user.id } });
}
```

Always verify on server — never rely on hidden form fields.

---

## RBAC Example

```tsx
if (session.user.role !== "admin") {
  return NextResponse.json({ error: "Forbidden" }, { status: 403 });
}
```

Check role in Route Handler / Server Action / RSC.

---

## Interview Talk Track

> "Middleware for coarse route protection and redirects; Server Components and Actions for authoritative auth checks. I use Auth.js or similar for OAuth, store sessions in HTTP-only cookies, and never expose secrets to Client Components."

---

## Practice Drills

1. Login flow: middleware + dashboard RSC check  
2. Server Action that rejects unauthenticated user  
3. Compare JWT vs database sessions for serverless  

**Next:** [streaming-suspense-rsc.md](streaming-suspense-rsc.md)
