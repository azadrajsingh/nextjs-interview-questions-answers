# Next.js Server Actions & Forms Interview Questions — Medium Notes

> **Next.js Server Actions interview questions** — form mutations, progressive enhancement, and validation.

**Related:** [Data fetching & caching](data-fetching-caching.md) · [Full Q&A](../nextjs-interview-questions-and-answers.md)

---

## What are Server Actions?

Async functions that run **on the server**, invoked from Client or Server Components / forms.

```tsx
// app/actions.ts
"use server";

import { revalidatePath } from "next/cache";

export async function createTodo(formData: FormData) {
  const title = formData.get("title") as string;
  if (!title?.trim()) return { error: "Title required" };
  await db.todo.create({ data: { title } });
  revalidatePath("/todos");
  return { success: true };
}
```

---

## Form with Server Action

```tsx
// app/todos/page.tsx
import { createTodo } from "../actions";

export default function TodosPage() {
  return (
    <form action={createTodo}>
      <input name="title" required />
      <button type="submit">Add</button>
    </form>
  );
}
```

Works **without JavaScript** (progressive enhancement).

---

## useFormState / useActionState (Client)

```tsx
"use client";
import { useActionState } from "react";
import { createTodo } from "./actions";

export function TodoForm() {
  const [state, formAction, pending] = useActionState(createTodo, null);
  return (
    <form action={formAction}>
      <input name="title" />
      {state?.error && <p>{state.error}</p>}
      <button disabled={pending}>Add</button>
    </form>
  );
}
```

---

## Inline Server Actions

```tsx
export default function Page() {
  async function deleteItem(formData: FormData) {
    "use server";
    const id = formData.get("id") as string;
    await db.item.delete({ where: { id } });
    revalidatePath("/items");
  }
  return <form action={deleteItem}>...</form>;
}
```

Colocated in same file — good for single-use actions.

---

## Calling from Client Component

```tsx
"use client";
import { updateProfile } from "./actions";

<button onClick={() => updateProfile({ name: "Alex" })}>Save</button>
```

Pass serializable arguments only.

---

## Security

- Server Actions are POST endpoints — use auth checks inside action  
- Validate input server-side (Zod)  
- Never trust client data  
- CSRF protection built-in (Next.js)  

---

## vs API Route for Mutations

Prefer Server Actions when:
- Form submission from your Next.js UI  
- Colocated with page, less boilerplate  

Prefer Route Handlers when:
- External webhooks, mobile app, third-party API consumers  

---

## Interview Talk Track

> "Server Actions let forms POST directly to server functions with progressive enhancement. I validate on server, revalidate cache after mutation, and use useActionState for pending/error UI in client forms."

---

## Practice Drills

1. Todo form with Server Action + revalidatePath  
2. Add Zod validation in action  
3. Compare Server Action vs POST /api/todos  

**Next:** [metadata-seo.md](metadata-seo.md)
