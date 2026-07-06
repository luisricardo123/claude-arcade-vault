# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Arcade Vault ("Es una plataforma para jugar online y competir por la mayor cantidad de puntos" — an online arcade platform for playing games and competing for high scores). The codebase is currently a fresh `create-next-app` scaffold with no custom features implemented yet.

## Spec Driven Design

This project follows Spec Driven Design via `/spec` and `/spec-impl` skills from the `Klerith/fernando-skills` skill pack (see https://github.com/Klerith/fernando-skills). Install/update with:

```bash
npx skills@latest add Klerith/fernando-skills
```

When implementing features, check whether `/spec` and `/spec-impl` skills are available and prefer that workflow (write/confirm a spec before implementing) over jumping straight to code.

## Commands

Package manager is **pnpm** (see `pnpm-lock.yaml` / `pnpm-workspace.yaml`).

```bash
pnpm dev      # start dev server (Next.js, Turbopack default)
pnpm build    # production build
pnpm start    # run production build
pnpm lint     # ESLint (flat config, eslint.config.mjs)
```

There is no test runner configured yet.

## Skills
Usa siempre /frontend-design para diseniar la interfaz de usuario.

## Architecture

- **Next.js 16** (App Router) with **React 19** and **TypeScript** in strict mode.
- `app/` — App Router root: `layout.tsx` (root layout, Geist fonts), `page.tsx` (home page), `globals.css` (Tailwind v4).
- Styling via **Tailwind CSS v4** through `@tailwindcss/postcss` — no `tailwind.config` file (v4 uses CSS-based config in `globals.css`).
- Path alias `@/*` maps to the repo root (`tsconfig.json`).
- `pnpm-workspace.yaml` currently only sets `allowBuilds`/`ignoredBuiltDependencies` (sharp, unrs-resolver) — this is not a multi-package monorepo at present.
