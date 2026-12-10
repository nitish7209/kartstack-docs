# Stage 1: catalog-service Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A catalog API that runs on your Mac with categories that have their own fields, products, search, and stock that can never be oversold.

**Architecture:** One Fastify service in TypeScript with its own Postgres database. Each feature folder (`categories`, `products`, `inventory`) owns its zod schemas, database queries and routes. Stock changes are single SQL statements inside transactions, and every change writes a `stock_movements` row.

**Tech Stack:** Node.js 26, TypeScript (strict, ESM), Fastify 5, zod 4 + `fastify-type-provider-zod`, `@fastify/swagger`, Drizzle ORM + drizzle-kit, `pg`, `jose`, Vitest, `@testcontainers/postgresql`, Postgres 18, Docker Compose.

**Spec:** `docs/superpowers/specs/2026-12-09-shop-platform-design.html`, sections "The shop's features", "How stock works", "Main API", "Backend standards", "Tests". Roadmap: `docs/superpowers/plans/2026-12-09-roadmap.md`.

## Global Constraints

- Repo path: `~/Desktop/nitish/shop-platform/kartstack-catalog-service`, git branch `main`. It's pushed to `github.com/ORG/catalog-service` after roadmap task 0.3.
- Node `26` (`.nvmrc`), `"type": "module"`, TypeScript `strict: true`. Commit `package-lock.json`. Install current stable versions; don't pin ranges by hand.
- Port `3001`. Database: one Postgres 18 database named `catalog`.
- Money: integer paise only. `price_paise` must be between `1` and `100000000`.
- Errors: `application/problem+json` with `{ type, title, status, detail }`, where `type` is `https://shop.example/problems/<code>`. Validation errors add `errors: [{ path, message }]`.
- Role claim: `https://shop.example/role`, with values `admin` or `customer`. A missing claim means `customer`. The machine permission is `reserve:stock` in the token's `scope` claim (space-separated).
- Category depth is at most 2, so a parent can't have its own parent.
- Commit titles: `type(scope): Subject starting uppercase`, with type one of `fix|feat|docs|ci|chore|refactor|style`.
- No secrets in git. `.dev-keys/` and `.env` go in `.gitignore`.

## Review Focus

1. **Same product twice in one order.** `[{p1, 2}, {p1, 1}]` is reserved as 3 units of `p1` and checked as one total. Test in Task 7.
2. **Editing a category's fields while products use them.** Removing a field that products use, adding a new **required** field, or changing a field's type is refused with `409 category-fields-in-use`. Adding an optional field is allowed. Test in Task 4.
3. **Correcting stock below what is reserved.** `on_hand` 5, `reserved` 4, and a correction of −2 is refused with `409 stock-below-reserved`. Nothing changes. Test in Task 7.
4. **Reserving a draft, archived or unknown product.** Returns `409 product-unavailable` with the product IDs, and nothing is reserved. Test in Task 7.
5. **Names that make bad or duplicate slugs.** `"Café Noir"` → `cafe-noir`, a second `"Cafe Noir"` → `cafe-noir-2`, and a name with no Latin letters (`"चाय"`) → `product-<first 8 chars of id>`. Test in Task 4.

---

## File Structure

```
catalog-service/
├── package.json  tsconfig.json  eslint.config.js  vitest.config.ts  drizzle.config.ts
├── .nvmrc  .gitignore  .dockerignore  Dockerfile  docker-compose.yml  README.md
├── openapi.json                     generated, committed
├── scripts/
│   ├── dev-token.ts                 local JWTs for curl
│   └── write-openapi.ts
├── src/
│   ├── main.ts                      start + clean shutdown
│   ├── app.ts                       buildApp(deps)
│   ├── config.ts                    loadConfig(env)
│   ├── db/  client.ts  schema.ts  migrate.ts  migrations/
│   ├── lib/  errors.ts  auth.ts  slug.ts  cursor.ts
│   ├── health/routes.ts
│   ├── categories/  schemas.ts  fields.ts  repo.ts  routes.ts
│   ├── products/    schemas.ts  repo.ts  search.ts  routes.ts
│   ├── inventory/   schemas.ts  service.ts  routes.ts
│   └── seed/  data.ts  seed.ts
└── test/
    ├── helpers/  db.ts  tokens.ts  app.ts
    └── *.test.ts                    one file per feature
```

---

### Task 1: Skeleton, settings and health checks

**Files:**
- Create: `package.json`, `tsconfig.json`, `eslint.config.js`, `vitest.config.ts`, `.nvmrc`, `.gitignore`, `src/config.ts`, `src/app.ts`, `src/main.ts`, `src/health/routes.ts`, `test/config.test.ts`, `test/health.test.ts`

**Interfaces:**
- Produces:
  - `type Config = { nodeEnv: 'development'|'test'|'production'; port: number; databaseUrl: string; auth: { issuer: string; audience: string; jwksUrl?: string; jwksFile?: string; roleClaim: string }; logLevel: string; reservationTtlMinutes: number }`
  - `loadConfig(env: NodeJS.ProcessEnv): Config`. Throws `Error` listing **every** bad variable.
  - `type AppDeps = { config: Config; db: Db; jwks: JWTVerifyGetKey }`
  - `buildApp(deps: AppDeps): Promise<FastifyInstance>`
  - Routes: `GET /livez` → `200 {status:"ok"}`. `GET /readyz` → `200 {status:"ok"}`, or `503 {status:"unavailable"}` when `select 1` fails.

- [ ] **Step 1: `git init`, write `package.json`** with scripts `dev` (tsx watch), `build` (tsc), `start`, `test` (vitest run), `lint`, `typecheck`, `db:generate`, `db:migrate`, `seed`, `openapi`, `openapi:check`. Install dependencies.
- [ ] **Step 2: Write failing tests** in `test/config.test.ts`:
  - `rejects missing DATABASE_URL and AUTH_ISSUER together`: the error message contains both names.
  - `requires exactly one of AUTH_JWKS_URL or AUTH_JWKS_FILE`: neither throws, and both throw.
  - `forbids AUTH_JWKS_FILE in production`: throws with `AUTH_JWKS_FILE`.
  - `applies defaults`: `port === 3001`, `roleClaim === 'https://shop.example/role'`, `reservationTtlMinutes === 30`.
- [ ] **Step 3: Run** `npm test -- config`. Expected: FAIL, `loadConfig` not found.
- [ ] **Step 4: Implement `loadConfig`** with one zod object, using `safeParse` and joining all issues.
- [ ] **Step 5: Write failing tests** in `test/health.test.ts`, using `app.inject` and a fake `db`:
  - `livez returns 200`.
  - `readyz returns 503 when the database query rejects`: body `{status:"unavailable"}`.
- [ ] **Step 6: Implement `buildApp` and the health routes.** Use the Fastify logger (pino) with `requestIdHeader: 'x-request-id'`.
- [ ] **Step 7: Implement `main.ts`.** On `SIGTERM` or `SIGINT`, call `app.close()` and close the pool. If closing takes more than 10 s, exit with code 1; otherwise exit 0.
- [ ] **Step 8: Run** `npm test && npm run typecheck && npm run lint`. Expected: all pass.
- [ ] **Step 9: Commit** `feat: Add service skeleton with settings and health checks`.

### Task 2: Database tables and migrations

**Files:**
- Create: `drizzle.config.ts`, `src/db/client.ts`, `src/db/schema.ts`, `src/db/migrate.ts`, `src/db/migrations/*` (generated), `test/helpers/db.ts`, `test/db.test.ts`

**Interfaces:**
- Produces:
  - `createDb(url: string): { db: Db; pool: Pool }`. `Db` is the Drizzle `NodePgDatabase<typeof schema>`.
  - `runMigrations(db: Db): Promise<void>`
  - `startTestDb(): Promise<{ db: Db; url: string; reset(): Promise<void>; stop(): Promise<void> }>`. It starts one Postgres 18 container per test file and truncates all tables on `reset`.
  - Tables:
    - `categories(id uuid pk, parent_id uuid null → categories RESTRICT, name text, slug text unique, fields jsonb default '[]', created_at, updated_at)`
    - `products(id uuid pk, sku text unique, name, slug unique, description text default '', category_id → categories RESTRICT, price_paise int check 1..100000000, status enum draft|published|archived default draft, attributes jsonb default '{}', search tsvector generated from name + description using 'simple', created_at, updated_at)`
    - `inventory(product_id pk → products CASCADE, on_hand int default 0 check ≥0, reserved int default 0 check ≥0, low_stock_threshold int default 5, check reserved ≤ on_hand)`
    - `stock_movements(id bigserial, product_id, kind enum restock|adjust|reserve|release|sale|return, on_hand_delta int, reserved_delta int, reason text, order_id uuid null, actor text, created_at)`
    - `reservations(id uuid, order_id uuid, product_id, quantity int check >0, status enum held|released|sold|returned, expires_at, created_at, unique(order_id, product_id))`
  - Extensions: `pgcrypto`, `pg_trgm`. Indexes: GIN on `products.search`, trigram GIN on `products.name`, btree on `(status, created_at, id)`.

- [ ] **Step 1: Write failing tests** in `test/db.test.ts`:
  - `migrations apply to an empty database`: `runMigrations` resolves twice in a row.
  - `inventory refuses reserved above on_hand`: inserting `on_hand 1, reserved 2` rejects with Postgres code `23514`.
  - `price must be at least 1 paisa`: `price_paise 0` rejects with `23514`.
- [ ] **Step 2: Run** `npm test -- db`. Expected: FAIL.
- [ ] **Step 3: Write `schema.ts`, run `npm run db:generate`,** and add the extensions and the generated `search` column to the migration SQL by hand if drizzle-kit doesn't emit them.
- [ ] **Step 4: Implement `createDb`, `runMigrations` and `startTestDb`.**
- [ ] **Step 5: Run** `npm test -- db`. Expected: PASS.
- [ ] **Step 6: Commit** `feat(db): Add catalog tables and migrations`.

### Task 3: Errors and login checks

**Files:**
- Create: `src/lib/errors.ts`, `src/lib/auth.ts`, `test/helpers/tokens.ts`, `test/helpers/app.ts`, `scripts/dev-token.ts`, `test/auth.test.ts`

**Interfaces:**
- Produces:
  - `class AppError extends Error { constructor(status: number, code: string, detail: string, extra?: Record<string, unknown>) }`
  - Helpers: `notFound(detail)`, `conflict(code, detail, extra?)`, `forbidden()`, `unauthorized(detail)`
  - The Fastify error handler maps `AppError`, zod validation errors (→ `400 validation`) and unknown errors (→ `500 internal`, detail hidden) to problem+json.
  - `type Principal = { sub: string; role: 'admin'|'customer'; scopes: Set<string> }`
  - `verifyToken(token: string, jwks: JWTVerifyGetKey, auth: Config['auth']): Promise<Principal>`. Checks the signature, `iss`, `aud` and `exp`, and only allows `RS256`.
  - Route hooks: `requireRole('admin')` and `requireScope('reserve:stock')` set `request.principal`.
  - Test helpers: `makeTestKeys(): Promise<{ jwks: JWTVerifyGetKey; sign(claims: object, opts?: { expiresIn?: string; audience?: string }): Promise<string> }>` and `buildTestApp(db): Promise<{ app; tokens: { admin: string; customer: string; machine: string } }>`
  - `npm run dev:token -- --role admin` prints a token signed with keys in `.dev-keys/`, creating the keys on first run.

- [ ] **Step 1: Write failing tests** in `test/auth.test.ts`, against a test route `GET /_test/admin` that uses `requireRole('admin')`:
  - `no token → 401` with `content-type` `application/problem+json` and `type` ending `/unauthorized`.
  - `customer token → 403`.
  - `admin token → 200`.
  - `expired token → 401`.
  - `wrong audience → 401`.
  - `HS256 token signed with a guessed secret → 401`.
  - `machine token with scope "reserve:stock" passes requireScope; customer token → 403`.
  - `unknown error → 500 without stack or message in body`.
- [ ] **Step 2: Run** `npm test -- auth`. Expected: FAIL.
- [ ] **Step 3: Implement `errors.ts`, `auth.ts`, the test helpers and `dev-token.ts`.**
- [ ] **Step 4: Run** `npm test -- auth`. Expected: PASS.
- [ ] **Step 5: Commit** `feat(auth): Add JWT checks and problem responses`.

### Task 4: Categories with their own fields

**Files:**
- Create: `src/lib/slug.ts`, `src/categories/schemas.ts`, `src/categories/fields.ts`, `src/categories/repo.ts`, `src/categories/routes.ts`, `test/slug.test.ts`, `test/categories.test.ts`, `test/fields.test.ts`

**Interfaces:**
- Produces:
  - `slugify(name: string): string`. Strips accents with NFKD, lowercases, turns any non `[a-z0-9]` run into `-`, and trims dashes. Returns `''` when nothing is left.
  - `uniqueSlug(base: string, taken: (s: string) => Promise<boolean>, fallbackId: string): Promise<string>`. An empty base becomes `product-<fallbackId.slice(0,8)>`. A taken slug gets `-2`, `-3` and so on.
  - `type FieldDef = { key: string /* ^[a-z][a-z0-9_]{0,30}$ */; label: string; type: 'text'|'number'|'enum'|'boolean'; required: boolean; options?: string[] /* enum only, 1–50 items */ }`
  - `validateAttributes(fields: FieldDef[], values: Record<string, unknown>): { ok: true } | { ok: false; errors: { path: string; message: string }[] }`. Rejects unknown keys, missing required keys, wrong types and enum values not in `options`.
  - `checkFieldChange(oldFields: FieldDef[], newFields: FieldDef[], usedKeys: Set<string>): string[]` returns the reasons the change is unsafe; empty means safe.
  - Routes: `GET /categories` (anyone) → tree `[{ id, name, slug, fields, children: [...] }]`. `POST /categories`, `PATCH /categories/:id` and `DELETE /categories/:id` require admin.

- [ ] **Step 1: Write failing tests** in `test/slug.test.ts` covering Review Focus 5: `"Café Noir"` → `cafe-noir`, a taken one → `cafe-noir-2`, `"चाय"` → `product-1a2b3c4d` (with that id prefix), and `"  --Hello__World--  "` → `hello-world`. Then implement `slug.ts` until they pass.
- [ ] **Step 1b: Write failing unit tests** in `test/fields.test.ts`:
  - `accepts {storage:"256", colour:"black"} for Phones fields`.
  - `rejects storage "1TB" not in options` (path `attributes.storage`).
  - `rejects unknown key "weight"`.
  - `rejects missing required key`.
  - `checkFieldChange: removing a used key, adding a required key and changing a type each return a reason; adding an optional key returns []`.
- [ ] **Step 2: Write failing API tests** in `test/categories.test.ts`:
  - `admin creates Electronics then Phones under it`: `201`, and the tree shows Phones in `children`.
  - `third level is refused`: a child under Phones → `400 validation`, `path: parentId`.
  - `customer cannot create → 403`.
  - `slug comes from the name and stays unique`: two "Audio" categories → `audio`, `audio-2`.
  - `delete with products → 409 category-not-empty`, and a parent whose child has products → `409 category-not-empty`.
  - `delete empty category → 204`.
  - `PATCH fields that remove a key used by a product → 409 category-fields-in-use`, with the reasons in `detail`.
- [ ] **Step 3: Run** `npm test -- categories fields`. Expected: FAIL.
- [ ] **Step 4: Implement** `fields.ts`, `repo.ts` and `routes.ts`, using `uniqueSlug` for category slugs.
- [ ] **Step 5: Run** `npm test -- categories fields`. Expected: PASS.
- [ ] **Step 6: Commit** `feat(categories): Add categories with their own fields and slugs`.

### Task 5: Products: create, edit, publish

**Files:**
- Create: `src/products/schemas.ts`, `src/products/repo.ts`, `src/products/routes.ts`, `test/products.test.ts`

**Interfaces:**
- Consumes: `validateAttributes`, `uniqueSlug` (Task 4), `requireRole` (Task 3).
- Produces:
  - `type ProductView = { id; sku; name; slug; description; categoryId; pricePaise: number; status; attributes; stock: { available: number; isLow: boolean } }`
  - Routes (admin): `POST /products` → `201 ProductView`, which also creates the `inventory` row with `on_hand 0`. `PATCH /products/:id` accepts any field including `status`. `GET /products/:slug` (anyone) → published only, otherwise `404`. Admins also see drafts.

- [ ] **Step 1: Write failing tests** in `test/products.test.ts`:
  - `admin creates a draft phone with valid attributes`: `201`, `status "draft"`, `stock.available 0`.
  - `attributes must match the category`: `"1TB"` → `400 validation`, path `attributes.storage`.
  - `price 0 or 12.5 → 400`.
  - `duplicate sku → 409 sku-taken`.
  - `draft is 404 for a customer and visible to an admin`.
  - `publish via PATCH {status:"published"}`, after which customers get `200`.
  - `moving to a category whose fields don't fit → 400 validation`.
- [ ] **Step 2: Run** `npm test -- products`. Expected: FAIL.
- [ ] **Step 3: Implement** the products schemas, repo and routes.
- [ ] **Step 4: Run** `npm test -- products`. Expected: PASS.
- [ ] **Step 5: Commit** `feat(products): Add product create, edit and publish`.

### Task 6: Product search, filters, sorting and pages

**Files:**
- Create: `src/lib/cursor.ts`, `src/products/search.ts`, `test/search.test.ts`
- Modify: `src/products/routes.ts` (add `GET /products`)

**Interfaces:**
- Consumes: `ProductView` (Task 5).
- Produces:
  - `encodeCursor(v: { k: string|number; id: string }): string` / `decodeCursor(s: string): {k; id}`. Uses base64url JSON. A bad cursor → `400 validation`.
  - `GET /products?category=<slug>&q=<text>&minPrice=&maxPrice=&inStock=true&attr.<key>=<value>&sort=newest|price_asc|price_desc&limit=1..50 (default 20)&cursor=` → `{ items: ProductView[], nextCursor: string|null }`.
  - Rules: published only. `category` includes its children. `q` uses `search @@ websearch_to_tsquery('simple', q)` **or** `similarity(name, q) > 0.3`. `inStock` means `on_hand - reserved > 0`. `attr.*` matches `attributes->>key`. Paging uses keyset on `(sortKey, id)`.

- [ ] **Step 1: Write failing tests** in `test/search.test.ts`, with seeded fixtures (8 products in 2 categories, prices 100–900 paise, 2 out of stock, 1 draft):
  - `category=electronics includes products in phones`.
  - `q=headfone finds "Headphones Pro"` (typo).
  - `inStock=true hides the 2 out-of-stock products`.
  - `attr.storage=256 returns only 256 GB phones`.
  - `price_asc pages of 3 return all 7 published items once each, in order, and the last page has nextCursor null`.
  - `drafts never appear`.
  - `cursor "abc" → 400 validation`.
- [ ] **Step 2: Implement** `cursor.ts`, then `search.ts` with Drizzle's `sql` template for the filters.
- [ ] **Step 3: Run** `npm test -- search`. Expected: PASS.
- [ ] **Step 4: Commit** `feat(products): Add search, filters and paging`.

### Task 7: Stock

**Files:**
- Create: `src/inventory/schemas.ts`, `src/inventory/service.ts`, `src/inventory/routes.ts`, `test/inventory.test.ts`, `test/reserve-race.test.ts`

**Interfaces:**
- Consumes: `Db` (Task 2), `requireRole` / `requireScope` (Task 3).
- Produces (all in `service.ts`; each runs in one transaction and writes `stock_movements` rows):
  - `adjustStock(db, { productId: string; kind: 'restock'|'adjust'; onHandDelta: number; reason: string; actor: string }): Promise<StockView>`. `restock` needs a delta > 0. `adjust` needs a reason of at least 3 characters. The result must keep `on_hand ≥ reserved`, otherwise `409 stock-below-reserved`.
  - `reserve(db, { orderId: string; items: { productId: string; quantity: number }[]; ttlMinutes: number }): Promise<{ replayed: boolean; reservations: { productId; quantity; expiresAt }[] }>`. Merges duplicate products, then locks in `productId` order. Each line runs `UPDATE inventory SET reserved = reserved + $q WHERE product_id = $id AND on_hand - reserved >= $q` (spec). Zero rows → roll back everything and throw `409 sold-out { productIds }`. Non-published or unknown → `409 product-unavailable { productIds }`. If the same `orderId` already has the same items → `replayed: true` and no change. Different items → `409 idempotency-mismatch`.
  - `release(db, { orderId; reason }): Promise<number>`, `commitSale(db, { orderId }): Promise<number>`, `returnStock(db, { orderId }): Promise<number>`. Each moves only rows in the matching earlier status (`held`, `held`, `sold`), returns the count, and repeating it changes nothing.
  - `releaseExpired(db, now: Date): Promise<number>`
  - `type StockView = { productId; onHand; reserved; available; lowStockThreshold; isLow: boolean }`
  - Routes: `POST /products/:id/stock` (admin), `GET /products/:id/stock-history?cursor=` (admin), `POST /reservations` (`reserve:stock`) → `201`, or `200` when replayed. Quantity is an integer from 1 to 100, and there are 1 to 50 items.

- [ ] **Step 1: Write failing tests** in `test/inventory.test.ts`:
  - `restock +10 then adjust −3 "damaged"`: onHand 7, and history has 2 rows, newest first.
  - `adjust without reason → 400`.
  - Review Focus 3: `on_hand 5, reserved 4, adjust −2 → 409 stock-below-reserved, nothing changes`.
  - `reserve 2 of 5`: available 3, reserved 2, movement `reserve`.
  - Review Focus 1: `[{p1,2},{p1,1}] reserves 3 of p1`, and with only 2 available → `409 sold-out [p1]`.
  - `sold-out on the second line undoes the first line`.
  - Review Focus 4: `draft or unknown product → 409 product-unavailable`, nothing reserved.
  - `same orderId and items → replayed, no double reserve`, and `same orderId, different items → 409 idempotency-mismatch`.
  - `commitSale`: onHand −2, reserved −2, and a second call returns 0. `release` frees held stock. `returnStock` after sale adds back.
  - `releaseExpired frees only reservations past expires_at`.
  - `isLow is true when available ≤ low_stock_threshold`.
  - `POST /reservations with a customer token → 403`, and quantity `0` or `101` → `400`.
- [ ] **Step 2: Write the failing race test** in `test/reserve-race.test.ts`: stock 10, then 50 parallel `reserve` calls of 1 unit with different `orderId`s on separate pool connections. Expect exactly 10 fulfilled, 40 rejected with `sold-out`, and final `reserved === 10`, `on_hand === 10`.
- [ ] **Step 3: Run** `npm test -- inventory reserve-race`. Expected: FAIL.
- [ ] **Step 4: Implement `service.ts`, then the routes.**
- [ ] **Step 5: Run** `npm test -- inventory reserve-race`. Expected: PASS. Run it 5 times to be sure it isn't flaky.
- [ ] **Step 6: Commit** `feat(inventory): Add stock changes and safe reservations`.

### Task 8: OpenAPI file, seed data, Docker and README

**Files:**
- Create: `scripts/write-openapi.ts`, `openapi.json`, `src/seed/data.ts`, `src/seed/seed.ts`, `Dockerfile`, `.dockerignore`, `docker-compose.yml`, `README.md`, `test/openapi.test.ts`, `test/seed.test.ts`

**Interfaces:**
- Consumes: everything above.
- Produces:
  - `npm run openapi` writes `openapi.json` (OpenAPI 3.1, title `catalog-service`). `npm run openapi:check` exits 1 if the file is out of date. Stage 2's oasdiff check reads this file.
  - `seed(db): Promise<void>` is idempotent, keyed on slug and SKU. It creates Electronics › Phones, Electronics › Headphones, Clothing › T-shirts and Books › Fiction with the spec's fields, plus 10 products in each (40 total, published). Stock varies from 0 to 50 with fixed values: at least 3 products at 0 and 3 below the limit.
  - Image: multi-stage, `node:26-alpine`, runs as the `node` user, `npm ci --omit=dev`, `CMD ["node","dist/main.js"]`. Migrations run as `node dist/db/migrate.js`.
  - Compose: `postgres:18-alpine` (healthcheck), a `migrate` one-shot, `catalog` on `localhost:3001`, `.dev-keys/` mounted read-only with `AUTH_JWKS_FILE`.

- [ ] **Step 1: Write failing tests:**
  - `test/openapi.test.ts`: `generated spec equals committed openapi.json` and `has paths /products, /categories, /reservations`.
  - `test/seed.test.ts`: `running seed twice gives 4 child categories and 40 products`.
- [ ] **Step 2: Implement** the script, the seed, the Dockerfile and the compose file.
- [ ] **Step 3: Run** `npm test`. Expected: every test passes.
- [ ] **Step 4: Verify by hand:**
  - `docker compose up --build -d`
  - `curl -s localhost:3001/readyz` → `{"status":"ok"}`
  - `curl -s "localhost:3001/products?category=electronics&inStock=true&sort=price_asc" | jq '.items | length'` → `20`
  - `docker compose exec catalog id -u` → not `0`
- [ ] **Step 5: Write the README.** Include what the service does, how to run it (`npm run dev:token`, curl examples), and the stock rules in 5 lines.
- [ ] **Step 6: Commit** `docs: Add OpenAPI file, seed data, Docker setup and README`.

**Stage 1 is done when** `docker compose up` works, all tests pass, and the race test shows exactly 10 orders for 10 items.
