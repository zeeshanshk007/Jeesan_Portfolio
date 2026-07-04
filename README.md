# Jeesan Shekh — Portfolio

A cinematic dark-mode portfolio built with **React 19 + TypeScript + Vite + Tailwind CSS v4 + Framer Motion**.

## Getting Started

```bash
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

## Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start local dev server at `localhost:5173` |
| `npm run build` | Production build → `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run typecheck` | Type-check with TypeScript |

## Tech Stack

- **React 19** + **TypeScript**
- **Vite 6** (build tool)
- **Tailwind CSS v4** (via `@tailwindcss/vite`)
- **Framer Motion** (animations)
- **Lucide React** + **React Icons** (icons)
- **Radix UI** (accessible primitives)

## Customising Content

All portfolio data lives in a single file:

```
src/data/portfolio.ts
```

Edit `SERVICES`, `PROJECTS`, `EXPERIENCE`, `CERTIFICATIONS`, `ACHIEVEMENTS`, and `SKILLS` arrays there.

## Deploying

After `npm run build` the `dist/` folder is a fully static site — deploy it to any static host:

- **Vercel**: `vercel --prod`
- **Netlify**: drag & drop `dist/`
- **GitHub Pages**: push `dist/` to `gh-pages` branch
