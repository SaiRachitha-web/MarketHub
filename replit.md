# MarketHub

A full-featured multi-vendor marketplace where customers can browse and buy products, vendors can manage their listings, and admins can oversee the whole platform.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 8080)
- `pnpm --filter @workspace/markethub run dev` — run the frontend (port 21338)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React + Vite, Tailwind CSS, TanStack Query, Wouter
- Auth: Clerk (managed by Replit, proxied through `/api/__clerk`)
- API: Express 5
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)

## Where things live

- `lib/db/src/schema/index.ts` — DB schema (users, categories, products, orders, cart_items)
- `lib/api-spec/openapi.yaml` — OpenAPI spec (source of truth for API contracts)
- `lib/api-client-react/src/generated/` — generated React Query hooks + Zod schemas
- `artifacts/api-server/src/routes/` — Express route handlers
- `artifacts/markethub/src/pages/` — frontend pages
- `artifacts/markethub/public/products/` — product images (headphones.png, keyboard.png, jacket.png, vase.png)

## Architecture decisions

- Contract-first API: all endpoints defined in OpenAPI spec, codegen provides type-safe hooks
- Clerk auth proxied through the Express backend at `/api/__clerk` to avoid cross-origin cookie issues
- Role-based access: `customer`, `vendor`, `admin` stored in the `users` table; set during onboarding
- Public routes (categories, featured products) don't require auth; cart/orders/vendor/admin do
- Product images served as static files from `artifacts/markethub/public/products/`

## Product

- **Customers**: browse the shop, view product detail, add to cart, place orders
- **Vendors**: dashboard with sales stats, manage own products, view own orders
- **Admin**: platform stats, manage all users (approve/suspend/change role), view all orders
- **Onboarding**: first-time users pick their role (customer or vendor) after sign-up

## Seed data

Three vendor accounts exist (sign up as a new user to become a customer, or set role via admin):
- 9 products across Electronics, Clothing, Home & Garden
- 5 categories total

## User preferences

_Populate as you build — explicit user instructions worth remembering across sessions._

## Gotchas

- After changing API routes, restart the `api-server` workflow (it builds fresh each time)
- After changing frontend code, Vite hot-reloads automatically
- `pnpm --filter @workspace/api-spec run codegen` must be run after updating `openapi.yaml`
- `pnpm --filter @workspace/db run push` must be run after updating the DB schema

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
- See the `clerk-auth` skill for Clerk configuration and customization
