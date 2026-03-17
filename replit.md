# Alhadidy Store Workspace

## Overview

Full-stack gaming top-up store built with React + Vite (frontend) and Express (backend), using PostgreSQL + Drizzle ORM.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **Frontend**: React + Vite + Tailwind CSS + Shadcn UI
- **Backend**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **State management**: Zustand (cart + auth)
- **Animations**: Framer Motion
- **Icons**: Lucide React

## Artifacts

- `artifacts/alhadidy-store` — React + Vite frontend (preview at `/`)
- `artifacts/api-server` — Express API server (preview at `/api`)

## Admin Credentials (HARD-CODED)

- **Username**: `elhadidy_store_admin10203040`
- **Password**: `elhadidy50208090159`
- **Admin Panel URL**: `/admin`

## Features

- Gaming store for PUBG, Free Fire, Lords Mobile top-ups
- 3 login methods: username/password, Google (simulated), Guest
- Points & loyalty system with referral codes
- Discount codes (single use per account)
- WhatsApp order auto-message to: 01552607489
- Admin panel with products, orders, discounts, settings management
- Maintenance mode toggle
- Trust counter display
- Terms & Privacy pages

## Structure

```text
artifacts-monorepo/
├── artifacts/
│   ├── alhadidy-store/     # React Vite frontend
│   └── api-server/         # Express backend
├── lib/
│   ├── api-spec/           # OpenAPI spec + Orval codegen
│   ├── api-client-react/   # Generated React Query hooks
│   ├── api-zod/            # Generated Zod schemas
│   └── db/                 # Drizzle ORM schema + DB
│       └── src/schema/
│           ├── users.ts
│           ├── products.ts
│           ├── orders.ts
│           ├── discount_codes.ts
│           └── settings.ts
```

## Database Tables

- `users` — User accounts with points, referral codes
- `products` — Game top-up products (pubg, freefire, lords_mobile)
- `orders` — Purchase orders with status tracking
- `discount_codes` — Discount codes with usage limits
- `discount_code_usages` — Per-user code usage tracking
- `points_history` — Points earning history
- `settings` — Key-value store for admin settings
- `sub_admins` — Sub-admin accounts with permissions

## API Routes

- `POST /api/auth/login` — User login
- `POST /api/auth/register` — User registration (with referral)
- `POST /api/auth/guest` — Guest login
- `POST /api/admin/login` — Admin login (hard-coded credentials)
- `GET/POST /api/products` — Products CRUD
- `GET/POST /api/orders` — Orders
- `GET /api/users/profile` — User profile
- `GET /api/users/points` — Points history
- `POST /api/discount/validate` — Validate discount code
- `GET/POST /api/discount/codes` — Discount codes management
- `GET/PUT /api/admin/settings` — Store settings
- `GET /api/admin/stats` — Dashboard statistics
- `GET /api/stats/total-customers` — Public customer counter
