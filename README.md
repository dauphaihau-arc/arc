# Arc

An e-commerce marketplace workspace where people come together to make, sell, buy, and collect unique items.

![Arc storefront homepage](./assets/screenshots/storefront-homepage-fcd84f15d5d2.png)

## Demo

| Resource | URL |
| --- | --- |
| Storefront | https://arc.hau.sarl |
| Seller | https://seller.arc.hau.sarl |
| Admin | https://admin.arc.hau.sarl |
| API Docs | https://api.arc.hau.sarl/docs |
| Arc diagrams | https://dauphaihau-arc.github.io/arc/ |
| Database ERD | https://dauphaihau-arc.github.io/api/ |

- [Demo guide](./docs/operations/demo-guide.md) — cross-environment demo accounts, smoke checks, and test flows.
- [Storefront screenshots](./docs/screenshots/storefront.md)
- [Seller screenshots](./docs/screenshots/seller.md)

## Product Capabilities

- **Multi-vendor marketplace** — multiple sellers can create shops and sell products through one customer storefront
- **Multi-currency pricing** — catalog and checkout flows support market-aware prices, presentment currency, exchange-rate metadata, and a seller settlement currency
- **Bilingual storefront and buyer messaging** — customers can browse, search, check out, and receive order, account, in-app, and Web Push messages in English or Vietnamese, with English fallback and no currency conversion; seller and admin surfaces remain English
- **Product catalog and inventory** — sellers manage physical or digital products, option-based variants and SKUs, images, stock levels, and AI-assisted product descriptions
- **Bulk product import** — sellers create product drafts in bulk from an XLSX template with row-level validation and a downloadable import report
- **Shipping profiles** — sellers define reusable shipping profiles with destination rates and delivery times, then assign a profile to each physical product
- **Product search** — customers can search products with suggestions, filters, facets, and category navigation
- **Product recommendations** — storefront flows surface best sellers, trending products, recently viewed items, and related products
- **Product reviews** — customers can rate purchased products, write reviews, and upload review images
- **Cart and checkout** — guest and signed-in customers can manage carts, apply promo codes, review shipping, and place cart or buy-now orders with card or cash-on-delivery payment
- **Payments and refunds** — card payments run through Stripe; customers can cancel before shipment, and sellers or admins can issue and retry refunds
- **Promotion management** — sellers can run scheduled percentage sales and create promo codes with product scope, redemption limits, and visibility
- **Customer account management** — users can manage profiles, addresses, notifications, orders, and reviews, and guests can track orders
- **Buyer-seller messaging** — customers and sellers can chat with conversation history, unread counts, and realtime delivery
- **Notifications** — customers and sellers receive in-app notifications for orders, fulfillment changes, refunds, support requests, payout outcomes, and completed exports; storefront customers can also enable web push
- **Seller dashboard** — sellers can track revenue, orders, units sold, average order value, recent orders, and top products over selectable periods
- **Order fulfillment workflows** — sellers can prepare, update, void, and reconcile shipments, handle cancellations, and process refunds
- **Order export** — sellers can export filtered orders to CSV, with direct downloads for small exports and background exports with progress and private download links
- **Seller finance and payouts** — sellers can view available and pending Seller Payable, onboard a payout account, review transactions and payout history, receive scheduled or manual payouts, and manage settlement currency
- **Admin back office** — role-gated operators can manage shops and shop-level finance, update order status, refunds, and support notes, administer users and roles, and review an audit trail

## Setup

```bash
git clone https://github.com/dauphaihau-arc/arc.git
cd arc
./scripts/clone-apps
```

`./scripts/clone-apps` clones `apps/api` and `apps/web` as independent Git checkouts on their default branches.

- [Local setup](./docs/operations/local-setup.md) — install dependencies, seed demo data, and run the API, storefront, and seller app locally.

## Workspace Structure

This repository is the parent workspace for the Arc project. The application code lives in its own repositories, cloned into `apps/` as independent Git checkouts, so each app keeps its own history and remote repository.

- Parent workspace: [dauphaihau-arc/arc](https://github.com/dauphaihau-arc/arc)
- Frontend app: [apps/web](apps/web) — [dauphaihau-arc/web](https://github.com/dauphaihau-arc/web)
- Backend app: [apps/api](apps/api) — [dauphaihau-arc/api](https://github.com/dauphaihau-arc/api)

## Tech Stack

### Frontend

- **Framework** — [Nuxt](https://nuxt.com/) (Vue 3)
- **UI and styling** — [Nuxt UI](https://ui.nuxt.com/), [Headless UI](https://headlessui.com/), [Tailwind CSS](https://tailwindcss.com/)
- **Data fetching and state** — [Vue Query](https://tanstack.com/query/latest/docs/framework/vue/overview), [Pinia](https://pinia.vuejs.org/)
- **Localization** — [Nuxt i18n](https://i18n.nuxtjs.org/)
- **Validation** — [Zod](https://zod.dev/)
- **Charts** — [Chart.js](https://www.chartjs.org/) with [vue-chartjs](https://vue-chartjs.org/)
- **Testing** — [Vitest](https://vitest.dev/), [Vue Test Utils](https://test-utils.vuejs.org/), [happy-dom](https://github.com/capricorn86/happy-dom)
- **Linting** — [Oxlint](https://oxc.rs/) with type-aware rules and [@stylistic](https://eslint.style/) JS plugins; [ESLint](https://eslint.org/) for Vue SFC, Tailwind, and custom rules
- **Type checking** — Nuxt `typecheck` (`vue-tsc`) for web apps and `tsc`/`vue-tsc` for workspace packages, run in one Turborepo task
- **Language** — [TypeScript](https://www.typescriptlang.org/)

### Backend

- **Framework and runtime** — [NestJS 11](https://nestjs.com/), Node.js 22, [Express 5](https://expressjs.com/)
- **Database and ORM** — [PostgreSQL](https://www.postgresql.org/), [MikroORM](https://mikro-orm.io/)
- **Cache, queues, and realtime** — [Redis](https://redis.io/), [BullMQ](https://bullmq.io/), [Socket.IO](https://socket.io/)
- **Catalog search** — [MongoDB](https://www.mongodb.com/) with [Atlas Search](https://www.mongodb.com/products/platform/atlas-search) (optional)
- **Messaging** — AMQP via [amqplib](https://www.npmjs.com/package/amqplib)
- **Storage and payments** — [AWS S3](https://aws.amazon.com/s3/), [Stripe](https://stripe.com/)
- **Auth and validation** — [JWT](https://jwt.io/), [Passport](https://www.passportjs.org/), [bcrypt](https://www.npmjs.com/package/bcrypt), [Zod](https://zod.dev/), [class-validator](https://github.com/typestack/class-validator)
- **AI and notifications** — [OpenAI](https://openai.com/), [web-push](https://www.npmjs.com/package/web-push)
- **Observability** — [OpenTelemetry](https://opentelemetry.io/), [Sentry](https://sentry.io/), [Pino](https://getpino.io/)
- **Testing** — [Jest](https://jestjs.io/)
- **Linting** — [Oxlint](https://oxc.rs/) with type-aware rules and `@stylistic`/`check-file` JS plugins
- **Type checking** — [tsrs](https://github.com/oxc-project/tsrs) 7.1 (Rust port of the TypeScript 7.1 compiler)
- **Language** — [TypeScript](https://www.typescriptlang.org/)

### Tooling

- **Monorepo** — [pnpm](https://pnpm.io/), [Turborepo](https://turborepo.com/)
- **API contract** — OpenAPI spec published as `@dauphaihau-arc/api-spec`, consumed with [openapi-typescript](https://openapi-ts.dev/)
- **Quality** — [Oxlint](https://oxc.rs/) (type-aware, with `@stylistic` and `check-file` JS plugins), [ESLint](https://eslint.org/) (web Vue, Tailwind, and custom rules), Husky, lint-staged

## Engineering

- **API contract** — the API authors one OpenAPI spec, generated in preview mode and committed, published as `@dauphaihau-arc/api-spec`, and compiled into committed frontend types; both repositories fail CI when the spec or generated types drift. [ADR 0007](./docs/adr/0007-the-api-contract-is-a-published-spec-package.md)
- **CI and verification** — the API and web repositories run their own CI; this workspace runs `./scripts/verify` locally for focused or full checks (`api`, `spec`, `api-types`, `architecture`, `web`, `seller`, `admin`, `storefront`, `inventory`).
- **Decision records** — accepted architecture decisions live in [docs/adr](./docs/adr).
- **Localization** — Storefront Language, Buyer Language Preference, Order Language, and buyer Outbound Message catalogs are documented in [Localization and Storefront Language](./docs/domain/localization/CONTEXT.md) and [ADR 0009](./docs/adr/0009-outbound-messages-use-recipient-language.md).
- **Agent harness** — repository routers, focused per-area guidance, and `tools/agent/repo-map` keep agent-assisted changes scoped. [Harness engineering](./docs/architecture/harness-engineering.md)

## Documentation

- [Backend patterns and capabilities](./apps/api/README.md#implemented-patterns-and-capabilities)
- [Frontend patterns and capabilities](./apps/web/README.md#implemented-patterns-and-capabilities)

## Commands

```bash
./scripts/clone-apps   # clone apps/api and apps/web as independent Git checkouts
./scripts/verify       # all checks; target: api | spec | api-types | architecture | web | seller | admin | storefront | inventory
```

## Contact

For any inquiries or feedback, feel free to contact [me](mailto:hi@hau.sarl).
