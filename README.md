# OBSCURA — The Gear Edit

A production-grade Next.js 16 product showcase website for premium camera/lens/accessory gear, with a full-featured admin panel, comparison workbench, and cinematic dark/light theme.

## Tech Stack

- **Framework**: Next.js 16 (App Router, Turbopack)
- **Language**: TypeScript 5
- **Styling**: Tailwind CSS 4
- **UI**: shadcn/ui components (Radix UI primitives)
- **State**: Zustand (with `persist` middleware for wishlist/compare/auth)
- **Animation**: Framer Motion
- **Theme**: next-themes (dark default, light switch)
- **Markdown**: Custom lightweight renderer for product content
- **Icons**: lucide-react
- **Database**: Prisma (schema only — app uses in-memory mock data via Zustand store)
- **Package Manager**: Bun (also works with npm/pnpm/yarn)

## Features

### Public Site
- **Hash-based SPA routing** — single `/` route, client-side navigation via `#/archive`, `#/product/:slug`, `#/compare`, `#/admin`
- **9-section homepage** — Hero (88vh, animated counters, layered gradients) → Top Picks → Camera Finder → Lens Finder → Accessories Finder → Budget → Latest Reviews → Trust Bar → Newsletter
- **Archive view** — URL-synced filters (type/category/tier/price/sort), responsive grid, empty state
- **Product detail** — markdown content, specs table, pros/cons callouts, reviews, related carousel, affiliate buy-link
- **Comparison workbench** (`#/compare`) — up to 6 slots, smart verdicts (Best Value / Top Rated / Most Popular / Most Features), overall scores, sticky columns, "differences only" mode, pros/cons toggle, in-page product picker with search + filters, shareable URL
- **Command palette** — Cmd+K / Ctrl+K global search across products, types, categories, and pages
- **Wishlist** — persisted per-browser, count badge in nav
- **Compare list** — persisted per-browser, count badge in nav
- **Dark/light theme** — next-themes with SSR-safe hydration
- **Mobile responsive** — sheet-based mobile nav, responsive grids, touch-friendly controls

### Admin Panel (`#/admin`)
- Password-protected gate (default password: `gearhaus2026`)
- **Dashboard** — stat cards, recent releases, stock alerts
- **Products manager** — search/filter/sort, inline edit dialog, delete confirmation, affiliate URL support
- **Types / Categories / Tiers / Groups managers** — full CRUD
- **Reviews manager** — verify toggle, delete
- **Pages manager** — static page CRUD with markdown content, template selection
- **Redirects manager** — SEO-safe URL mappings with status codes
- **Media library** — image/video/document management (mock)
- **Automation** — jobs (cron-style), rules (trigger/condition/action), run logs
- **AI Studio** — generation logs, service health dashboard
- **Activity log** — audit trail for all admin actions
- **Site settings** — global config, feature flags, social links

## Project Structure

```
src/
├── app/
│   ├── layout.tsx          # Root layout with ThemeProvider + Toaster
│   ├── page.tsx            # Renders <AppShell />
│   ├── globals.css         # Tailwind + cinematic palette tokens
│   └── api/
│       ├── route.ts        # Health check
│       └── ai-generate/route.ts  # Mock AI generation endpoint
├── components/
│   ├── app-shell.tsx       # Router switch + Nav + Footer
│   ├── theme-provider.tsx
│   ├── theme-toggle.tsx
│   ├── site/
│   │   ├── nav.tsx         # Sticky nav with logo, links, search, badges
│   │   └── footer.tsx
│   ├── showcase/
│   │   ├── hero.tsx
│   │   ├── top-picks.tsx
│   │   ├── finder-section.tsx
│   │   ├── budget-section.tsx
│   │   ├── latest-reviews.tsx
│   │   ├── trust-bar.tsx
│   │   ├── newsletter.tsx
│   │   ├── product-card.tsx
│   │   ├── product-card-mini.tsx
│   │   ├── product-carousel.tsx
│   │   ├── rating-stars.tsx
│   │   ├── badge.tsx
│   │   ├── filter-bar.tsx
│   │   ├── markdown-renderer.tsx
│   │   ├── animated-counter.tsx
│   │   ├── section-heading.tsx
│   │   ├── command-palette.tsx
│   ├── views/
│   │   ├── home-view.tsx
│   │   ├── archive-view.tsx
│   │   ├── product-detail-view.tsx
│   │   ├── compare-view.tsx
│   │   ├── admin-view.tsx
│   │   └── admin/
│   │       ├── admin-login.tsx
│   │       ├── admin-dashboard.tsx
│   │       ├── admin-products.tsx
│   │       ├── admin-types.tsx
│   │       ├── admin-categories.tsx
│   │       ├── admin-tiers.tsx
│   │       ├── admin-groups.tsx
│   │       ├── admin-reviews.tsx
│   │       ├── admin-pages.tsx
│   │       ├── admin-redirects.tsx
│   │       ├── admin-media.tsx
│   │       ├── admin-automation.tsx
│   │       ├── admin-ai-studio.tsx
│   │       ├── admin-activity.tsx
│   │       └── admin-settings.tsx
│   └── ui/                  # shadcn/ui primitives (40+ components)
├── lib/
│   ├── router.tsx           # Hash router with hydration-safe init
│   ├── store.ts             # Zustand stores: catalog, wishlist, compare, UI
│   ├── types.ts             # Domain types
│   ├── mock-data.ts         # 19 products, 3 types, 12 categories, 4 tiers
│   ├── colors.ts            # Deterministic color system per entity
│   ├── use-mounted.ts       # SSR-safe persisted store reads
│   ├── utils.ts             # cn() helper
│   └── db.ts                # Prisma client
└── hooks/
    ├── use-toast.ts
    └── use-mobile.ts
```

## Getting Started

### Prerequisites

- Node.js 18+ (or Bun 1.0+)
- npm / pnpm / yarn / bun (any works)

### Installation

```bash
# Using bun (recommended — fastest)
bun install

# Or npm
npm install
```

### Environment

Create a `.env` file in the project root:

```env
DATABASE_URL=file:./db/custom.db
```

> Note: The app currently uses in-memory mock data via the Zustand store. The Prisma schema is included for future database integration but is not required to run the demo.

### Development

```bash
# Using bun
bun run dev

# Or npm
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Production Build

```bash
bun run build
bun run start
```

## Admin Access

Navigate to `#/admin` (or click the Shield icon in the nav).

**Default password:** `gearhaus2026`

> The password is stored as a constant in `src/lib/store.ts` for demo purposes. In production, replace this with a real authentication system (NextAuth, Clerk, etc.).

## Key Routes

| Route | Description |
|-------|-------------|
| `#/` | Homepage (9 sections) |
| `#/archive` | Filterable product grid |
| `#/archive?type=cameras&tier=flagship` | Pre-filtered archive |
| `#/product/:slug` | Product detail page |
| `#/compare` | Comparison workbench (up to 6 products) |
| `#/compare?a=slug1&b=slug2` | Pre-populated comparison (shareable) |
| `#/admin` | Admin login + dashboard |

## Architecture Notes

### Hydration Safety
The hash router uses a constant `INITIAL_ROUTE` (always `/`) on both server and client. The real URL is read inside `useEffect` after hydration. Additionally, components that read from persisted Zustand stores (`useWishlist`, `useCompare`) gate their reads behind a `useMounted()` hook to ensure SSR and the first client render produce identical markup.

### Generic Data Model
The schema is future-proof: `ProductGroup → ProductType → Category → Tier → Product → Review`. Adding a new product type (e.g., "drones") requires no schema migration — just add a row to the `PRODUCT_TYPES` array in `mock-data.ts`.

### Deterministic Color System
Each entity (type/category/tier/tag) gets a deterministic color derived from its slug. Colors are reused across badges, borders, CTAs, and glows for visual consistency.

## License

This is a demo project. All product data is fictional.

## Worklog

See `worklog.md` for a detailed development history across all sessions.
