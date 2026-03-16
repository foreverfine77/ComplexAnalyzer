# AGENTS.md

## Cursor Cloud specific instructions

### Project overview
ComplexAnalyzer (复数数据分析器) is a client-side-only React SPA for analyzing complex numbers. No backend, no database, no external services. The UI is in Simplified Chinese.

### Tech stack
React 18 + TypeScript + Vite + Tailwind CSS v4 (pre-compiled in `src/output.css`) + shadcn/ui components.

### Key commands
| Action | Command |
|--------|---------|
| Dev server | `npm run dev` (Vite on port 5173) |
| Type check / lint | `npx tsc --noEmit` |
| Build | `npm run build` |
| Preview build | `npm run preview` |

### Non-obvious notes
- The repo originally shipped only `src/` files. The scaffolding files (`package.json`, `tsconfig.json`, `vite.config.ts`, `index.html`) were recreated as part of environment setup.
- Tailwind CSS is **pre-compiled** in `src/output.css` and imported directly by `src/main.tsx`. There is no Tailwind build step at dev time.
- There is no test framework configured; lint is done via `tsc --noEmit`.
- No `.env` files or secrets are required.
