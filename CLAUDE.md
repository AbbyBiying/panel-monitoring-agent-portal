# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build & Development Commands

- `pnpm dev` — Start development server
- `pnpm build` — Production build
- `pnpm start` — Start production server
- `pnpm lint` — Run ESLint

## Tech Stack

- **Next.js 16** with App Router (`src/app/`)
- **React 19** with TypeScript (strict mode)
- **Tailwind CSS v4** via PostCSS
- **ESLint 9** flat config with Next.js Core Web Vitals + TypeScript rules
- **pnpm** as package manager

## Architecture

- App Router convention: routes defined by file structure under `src/app/`
- Path alias: `@/*` maps to `./src/*`
- Fonts: Geist Sans and Geist Mono loaded via `next/font/google` in root layout
- Styling: Tailwind utility classes with dark mode support via `prefers-color-scheme` and `dark:` prefix
- Theme variables defined in `src/app/globals.css`
