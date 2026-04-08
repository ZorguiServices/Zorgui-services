# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Artifacts

### Zorgui Services (`artifacts/zorgui-services/`)
- **Type**: React + Vite static frontend (presentation-first)
- **Preview Path**: `/`
- **Purpose**: Professional bilingual (Arabic RTL / French LTR) website for a Tunisian public notary office
- **Features**:
  - Language switcher (Arabic / French) with RTL/LTR direction support via Zustand store
  - Hero section with logo, gradient background, WhatsApp & call CTAs
  - Services grid (8 categories: administrative, legal, labor, social security, visas, expats, students, office)
  - Why Us section with animated trust pillars
  - Statistics section with animated counters
  - Appointment booking form (react-hook-form)
  - File tracking widget with mock case status
  - About Us section (Zorgui Mohamed Salah)
  - Blog/tips cards
  - Contact form + info sidebar
  - Floating WhatsApp button, scroll-to-top
  - Framer Motion scroll animations
- **Dependencies**: zustand (state management for i18n), framer-motion, lucide-react, react-hook-form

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

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.
