# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Next.js 16 (canary) project with React 19, using the App Router architecture. It is not a standard Next.js setup — APIs, conventions, and file structure may differ from older versions.

## Common Commands

```bash
cd react-starter-lab

npm run dev      # Start development server
npm run build    # Production build
npm run start    # Start production server
npm run lint     # Run ESLint
```

No test runner is configured.

## Architecture

- **App Router**: Uses `app/` directory with React Server Components by default. Client components require `'use client'` directive.
- **Styling**: Tailwind CSS v4 with `@tailwindcss/postcss`. Theme tokens defined in `app/globals.css` using CSS `@theme inline` variables.
- **TypeScript**: Strict mode enabled. Path alias `@/*` maps to project root.
- **Fonts**: Google Fonts loaded via `next/font/google` (Geist, Geist_Mono).

## Key File Patterns

- `app/layout.tsx` — Root layout with font variables and metadata
- `app/page.jsx` — Home page (note: `.jsx` not `.tsx` in this project)
- `app/like-button.jsx` — Example client component with `'use client'`
- `app/globals.css` — Global styles with Tailwind v4 theme tokens
- `next.config.ts` — Next.js configuration (currently minimal)

## Important Notes

- **Next.js 16/React 19**: This is a bleeding-edge setup. Check `node_modules/next/dist/docs/` for latest documentation before implementing features.
- ESLint config extends `eslint-config-next/core-web-vitals` and `eslint-config-next/typescript`.
- No database, auth, or API routes are configured in this starter.
