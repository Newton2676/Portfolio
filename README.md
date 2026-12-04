# Portfolio — Guillain Le Cocguen

My personal portfolio website: **bilingual (FR/EN)**, terminal-inspired dark
design, built with **React + Vite** and deployed on Vercel.

**Live:** https://portfolio-puce-rho-zkdsb3jamg.vercel.app

## Features

- **Bilingual FR/EN** — in-app language toggle, all copy in both languages
- **Single-component architecture** — the entire UI lives in one file, `src/App.jsx`
- **Self-contained bundle** — the portrait and images are embedded as base64:
  zero external asset requests
- **Custom design system, no UI framework** — design tokens driving a
  GitHub-dark palette, JetBrains Mono for terminal accents, Inter for text
- Sections: about, experience, projects, hackathons, contact
  (GitHub, LinkedIn, email)

## Tech stack

| Layer | Choice |
|-------|--------|
| UI | React 18 |
| Build | Vite 5 |
| Icons | lucide-react |
| Styling | plain CSS via design tokens (no framework) |
| Deploy | Vercel |

## Run locally

```bash
npm install
npm run dev
```

## Build for production

```bash
npm run build
```

## Project structure

```text
├── index.html
├── package.json
├── vite.config.js
└── src/
    ├── main.jsx    # entry point
    └── App.jsx     # the whole app: layout, design tokens, FR/EN copy, embedded images
```
