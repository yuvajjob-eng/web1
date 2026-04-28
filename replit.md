# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)

## Artifacts

### Glisten Graphics (`artifacts/glisten-graphics`)
- **Kind**: react-vite (web)
- **Preview path**: `/`
- **Description**: Premium creative agency homepage for Glisten Graphics — a full single-page scrolling experience with 20 sections including sticky navbar, editorial hero, marquee strip, portfolio grid, services accordion, testimonials, FAQ, process steps, awards, blog articles, and footer.
- **Tech**: React + Tailwind CSS + Framer Motion, Anton display font, warm cream/charcoal/orange aesthetic
- **Components**: `src/components/layout/` (Navbar, Footer), `src/components/home/` (HeroSection, MarqueeSection, WorkSection, ServicesSection, AboutSection, ContentSection), `src/pages/home.tsx`

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.
