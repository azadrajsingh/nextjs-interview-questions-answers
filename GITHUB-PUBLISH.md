# Publish This Folder on GitHub (Manual — You Create the Repo)

This folder is **git-repo ready**. You create the GitHub repository yourself.

---

## 1. Create Repository

https://github.com/new

| Field | Value |
|-------|-------|
| **Name** | `nextjs-interview-questions-answers` |
| **Description** | `Free Next.js interview questions & answers for students and engineers — App Router, RSC, SSR/SSG/ISR, caching, middleware & Server Actions (easy to advanced) with code notes. Open source.` |
| **Visibility** | Public |
| **Initialize** | Leave unchecked: README, .gitignore, license |

---

## 2. Topics

```
nextjs
next-js
nextjs-interview-questions
react-server-components
app-router
ssr
ssg
fullstack-interview
frontend-interview
vercel
interview-preparation
open-source
```

---

## 3. Push (You Run)

```powershell
cd d:\Interview-preparation\nextjs-interview-questions-answers

git init
git add .
git status
git commit -m "Initial commit: Next.js interview questions and answers — open source"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/nextjs-interview-questions-answers.git
git push -u origin main
```

---

## 4. Optional: GitHub Pages

Settings → Pages → branch `main` → `/ (root)`.
