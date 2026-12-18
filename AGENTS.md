# AGENTS.md

## Repo Structure

This is **not** a monorepo. Each top-level directory is an independent project or artifact with its own dependencies. Do not assume shared tooling or config across directories.

**Critical:** Directory names contain spaces (e.g. `typescript websites/`, `web dev/`, `my cv/`). Always quote paths in shell commands.

## Key Projects

### `typescript websites/export-client/` — AN-Infratech Corporate Website (PRIMARY)

- **Stack:** Next.js 16, React 19, TypeScript 5, Tailwind CSS 4, shadcn/ui (New York style)
- **Router:** App Router (`app/` directory)
- **Deployed to Vercel** (`.vercel/` present)

```bash
cd "typescript websites/export-client"
npm install
npm run dev      # next dev
npm run build    # next build
npm run lint     # eslint
```

- React Compiler is enabled via `babel-plugin-react-compiler` and `reactCompiler: true` in `next.config.ts` — this is non-default behavior
- Components use `components.json` (shadcn) — run `npx shadcn@latest add <component>` to add UI components
- Smooth scroll via Lenis, WebGL effects via OGL, animations via Framer Motion
- No typecheck command — `next build` runs TypeScript checking as part of the build
- No test framework

### `typescript websites/learning type script/` — Glyph Dashboard

- **Stack:** React 19, Vite 8, TypeScript 6, Supabase (realtime)
- Nothing-Phone-inspired monochrome dashboard with real-time data from Supabase

```bash
cd "typescript websites/learning type script"
npm install
npm run dev       # vite
npm run build     # tsc && vite build
```

- Supabase URL and anon key are hardcoded in `src/supabase.ts`

### `diac-cms-similar/` — DIAC CMS Clone (gitignored)

- **Stack:** React 19, Vite 8, TypeScript 6, Tailwind CSS 4, react-router-dom
- Gitignored — not tracked in version control

```bash
cd diac-cms-similar
npm install
npm run dev       # vite --host
npm run build     # tsc -b && vite build
npm run lint      # eslint
```

## Other Directories

- `diac-copy/` — Saved HTML copies of DIAC case management system UI (vanilla HTML/CSS/JS, Bootstrap, jQuery). Gitignored. Open HTML files directly in browser.
- `web dev/`, `web graphics/`, `webdev-localllm/`, `my cv/` — Standalone HTML experiments. No build required.
- `Dreamweaver/` — Contains `assignment vdc/` subfolder.
- `saumya wesite foxnut/` — Contains `website/wesite/` nested structure with screenshots.
- `saumya-cms/` — Empty directory.
- `cs_design_cv_template.html` — Standalone HTML file at root.

## What's NOT Here

- No CI/CD (no `.github/workflows/`, no pipeline config)
- No test framework (no Jest, Vitest, Playwright)
- No Prettier config (only ESLint in Next.js and diac-cms-similar projects)
- No `.env` files or environment setup docs
- No Makefile, Dockerfile, or deployment scripts beyond Vercel
- No monorepo tooling (no nx, turborepo, lerna, workspaces)

## Working Conventions

- Commit messages are terse ("no message", "lol", "RAT") — do not infer meaning from them
- `.gitignore` excludes: `diac-copy/`, `diac-cms-similar/`, `AGENTS.md`
- TypeScript 6 is used in some projects (not the default 5.x — don't downgrade)
- Some projects use `"type": "module"` (ESM), others `"type": "commonjs"` — check `package.json` before assuming
