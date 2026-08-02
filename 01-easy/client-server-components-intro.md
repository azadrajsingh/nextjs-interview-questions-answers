# Next.js Client vs Server Components — Easy Notes

> **React Server Components interview questions** — when to use Server vs Client Components in Next.js App Router.

**Related:** [Data fetching (medium)](../02-medium/data-fetching-caching.md) · [Full Q&A](../nextjs-interview-questions-and-answers.md)

---

## Default: Server Components

All components in `app/` are **Server Components** unless marked `"use client"`.

```tsx
// app/users/page.tsx — Server Component (no directive)
export default async function UsersPage() {
  const users = await db.users.findMany();
  return <ul>{users.map(u => <li key={u.id}>{u.name}</li>)}</ul>;
}
```

---

## Client Components

Add `"use client"` at top of file:

```tsx
"use client";

import { useState } from "react";

export function Counter() {
  const [n, setN] = useState(0);
  return <button onClick={() => setN(n + 1)}>{n}</button>;
}
```

**Required for:** hooks, event handlers, browser APIs, Context providers (most cases).

---

## Composition Pattern

Server Component imports Client Component:

```tsx
// app/page.tsx — Server
import { LikeButton } from "./like-button"; // "use client"

export default async function Post({ id }) {
  const post = await getPost(id);
  return (
    <article>
      <h1>{post.title}</h1>
      <LikeButton postId={id} />
    </article>
  );
}
```

**Pass serializable props only** — no functions from server to client (except Server Actions).

---

## Decision Table

| Need | Component type |
|------|----------------|
| Fetch DB/API on server | Server |
| `useState`, `useEffect` | Client |
| `onClick`, forms with instant feedback | Client |
| Hide API keys, secrets | Server |
| Reduce JS bundle | Server (default) |

---

## What Server Components Can't Do

- Use hooks  
- Attach event listeners  
- Access `window`, `localStorage`  
- Use Context consumers (unless wrapped)  

---

## Interview Talk Track

> "I default to Server Components for data fetching and static structure. I add 'use client' only at leaves that need interactivity. This keeps secrets on the server and shrinks the client bundle."

---

## Practice Drills

1. Split page: server-fetched list + client filter input  
2. Explain why you can't pass a function prop from Server to Client  
3. List 4 reasons to prefer Server Components  

**Next:** [data-fetching-caching.md](../02-medium/data-fetching-caching.md)
