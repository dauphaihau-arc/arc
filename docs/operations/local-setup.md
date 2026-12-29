# Local Setup

Use this guide to run Arc on a local machine with seeded demo data.

## Prerequisites

- Git 2.x
- Docker and Docker Compose
- `just`
- Node.js `22.x` and PNPM `9.x` for the API
- Node.js `20.20.2` and PNPM `9.x` for the web workspace

## Clone The Workspace

```bash
git clone https://github.com/dauphaihau-arc/arc.git
cd arc
./scripts/clone-apps
```

`apps/api` and `apps/web` are independent Git checkouts ignored by the parent
workspace and cloned on their default branches; rerun `./scripts/clone-apps` to
fast-forward them when they are clean. Commit and pull inside each app directory.

## Local URLs

| App | URL |
| --- | --- |
| API | `http://localhost:4000` |
| Storefront | `http://localhost:4001` |
| Seller | `http://localhost:4002` |
| Grafana | `http://localhost:3001` |

## API Setup

Run API commands from `apps/api`.

```bash
cd apps/api
just infra-up
just api-install
cp api/.env.example api/.env
just db-migration-up
just seed-full
```

## Run API

Start the API and worker in separate terminals.

```bash
cd apps/api
just api-up-observability
```

```bash
cd apps/api
just api-worker-up-observability
```

Useful local endpoints after startup:

- API docs: `http://localhost:4000/docs`
- OpenAPI JSON: `http://localhost:4000/docs/openapi.json`
- Readiness: `http://localhost:4000/health/ready`
- Queues: `http://localhost:4000/ops/queues`
- Grafana: `http://localhost:3001`
- Observability flow diagram: [Observability Flow — Arc API](https://dauphaihau-arc.github.io/arc/observability-flow.html)

## Web Setup

Run web commands from `apps/web`.

```bash
cd apps/web
pnpm install
```

If an app needs local API access, copy the app environment example first:

```bash
cp apps/storefront/.env.example apps/storefront/.env
cp apps/seller/.env.example apps/seller/.env
```

## Run Web Apps

Start the storefront:

```bash
cd apps/web
pnpm dev:storefront
```

Open `http://localhost:4001`.

Start the seller app in a separate terminal:

```bash
cd apps/web
pnpm dev:seller
```

Open `http://localhost:4002`.

## API Contract Artifacts

Regenerate the committed spec and frontend types after changing DTOs or
controllers.

1. Generate the spec from the API app:

   ```bash
   cd apps/api/api
   pnpm spec:generate
   ```

2. Publish the package version (the API repo does this on merge to
   `production`), then generate frontend types from the installed package:

   ```bash
   cd apps/web
   pnpm generate:api-types
   ```

Neither step requires the API server to be running. The frontend reads the
spec from `@dauphaihau-arc/api-spec`, so installing dependencies requires a
`NODE_AUTH_TOKEN` with `read:packages` for the `dauphaihau-arc` scope.

## Seeded Local Accounts

The demo seed includes these useful accounts in `apps/api/seed-data/auth-users.tsv`:

| Role | Email | Password |
| --- | --- | --- |
| Admin | `admin@example.com` | `Password123!` |
| Customer | `member@example.com` | `Password123!` |
| Customer | `buyer.aiden@example.com` | `Password123!` |
| Seller | `maker.olive@example.com` | `Password123!` |
| Seller | `maker.mason@example.com` | `Password123!` |

Use local-only seed files for extra local data instead of editing shared TSV files. See `apps/api/seed-data/README.md`.

## Quick Run Check

- API readiness endpoint returns healthy.
- Storefront home, search, product detail, cart, checkout start, account, orders, messages, and notifications load.
- Seller sign-in, shop dashboard, product management, inventory, orders, promotions, and messages load.
- Auth state survives refresh and redirects protected routes correctly.
- Seeded images render from the configured storage backend.
- Currency, shipping, Promo Code, and checkout calculations are consistent between UI and API responses.

## Common Issues

- Missing API env: copy `apps/api/api/.env.example` to `apps/api/api/.env`.
- Empty catalog or missing images: rerun `just seed-full` from `apps/api`.
- Port conflicts: stop the existing process or change the app port in the app-specific environment.
- Stale database state: run `just db-fresh-demo` from `apps/api`.
- Storage state out of sync: run `just storage-fresh` from `apps/api`.
