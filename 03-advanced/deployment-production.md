# Next.js Deployment & Production Interview Questions — Advanced Notes

> **Next.js deployment interview questions** — Vercel, Docker, environment variables, and production checklist.

**Related:** [Performance & caching](performance-caching-strategies.md) · [Full Q&A](../nextjs-interview-questions-and-answers.md)

---

## Build Commands

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint"
  }
}
```

- `next build` — production build + static optimization  
- `next start` — Node server for self-hosting  

---

## Vercel Deployment

Zero-config for Next.js (same company):

1. Connect Git repo  
2. Auto-detect Next.js  
3. Preview deployments per PR  
4. Edge middleware + ISR on CDN  

Environment variables in Vercel dashboard per environment.

---

## Environment Variables

```bash
# .env.local (never commit)
DATABASE_URL=postgresql://...
NEXTAUTH_SECRET=...
```

```tsx
// Server-only (default for non-NEXT_PUBLIC_)
process.env.DATABASE_URL

// Exposed to browser — must prefix
process.env.NEXT_PUBLIC_API_URL
```

**Rule:** Only `NEXT_PUBLIC_*` reaches client bundle.

---

## Docker Self-Host

```dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:20-alpine
WORKDIR /app
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/public ./public
ENV NODE_ENV=production
CMD ["node", "server.js"]
```

Enable `output: 'standalone'` in `next.config.ts` for smaller image.

---

## Static Export

```ts
// next.config.ts
const nextConfig = { output: "export" };
```

Fully static HTML — no SSR, Server Actions, or Route Handlers requiring server. Good for static sites on S3/GitHub Pages.

---

## Production Checklist

- [ ] `next build` passes with no errors  
- [ ] Env vars set in hosting platform  
- [ ] `NEXT_PUBLIC_*` audited — no secrets  
- [ ] Image domains in `next.config`  
- [ ] Error monitoring (Sentry)  
- [ ] Analytics / Core Web Vitals  
- [ ] Database connection pooling for serverless  
- [ ] CSP / security headers (middleware or next.config headers)  

---

## Headers & Security

```ts
// next.config.ts
async headers() {
  return [{
    source: "/(.*)",
    headers: [
      { key: "X-Frame-Options", value: "DENY" },
      { key: "X-Content-Type-Options", value: "nosniff" },
    ],
  }];
}
```

---

## CI/CD

```yaml
# GitHub Actions sketch
- run: npm ci
- run: npm run lint
- run: npm run build
- run: npm test
```

Preview on Vercel/Netlify; promote to production on merge to main.

---

## Interview Talk Track

> "I deploy to Vercel for zero-config Next.js features, or Docker with standalone output for self-host. Secrets stay server-side; only NEXT_PUBLIC vars go to client. I verify build in CI and use preview deployments for PR review."

---

## Practice Drills

1. List env vars: server vs client-safe  
2. Explain standalone Docker vs default next start  
3. When static export is wrong choice  

**Next:** [Advanced code notes](../05-code-notes/03-advanced-code.md)
