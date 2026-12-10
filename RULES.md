# Coding Rules

These apply to all 8 repos. Each repo's `CLAUDE.md` repeats the short version and links here.

## 1. No hardcoding
- URLs, ports, issuers, hosts and timeouts come from config, read once in `loadConfig`. Never read `process.env` anywhere else.
- Fixed business values (price range, max quantity, reservation time) are named constants in one place, such as `MAX_ITEM_QUANTITY`.
- Why: one place to change, and the same image runs in every environment.

## 2. No secrets in git
- Secrets come from the environment or a secret store. Never from code.
- `.env`, `.dev-keys/` and `*.pem` are in `.gitignore`.
- Commit only `.env.example`, with fake values.
- Never log secrets, tokens or passwords.
- Why: the repos are public, and a leaked key is found within minutes.

## 3. Naming

Why: one style everywhere means anyone can guess a name without searching.

### Code (backend and frontend)

| Thing | Style | Example |
|---|---|---|
| Files and folders | `kebab-case` | `stock-service.ts` |
| React component files | `PascalCase` | `ProductCard.tsx` |
| Variables, functions | `camelCase`, verb first for functions | `reserveStock` |
| Booleans | start with `is`, `has`, `can` | `isLow`, `hasStock` |
| Types, classes, React components | `PascalCase`, no `I` prefix | `ProductView` |
| Constants | `UPPER_SNAKE` | `MAX_ITEM_QUANTITY` |
| React hooks | start with `use` | `useCart` |
| Test files | `<name>.test.ts`, next to the feature or in `test/` | `inventory.test.ts` |
| Test names | say what happens | `refuses a 3rd item when 2 are left` |
| Env vars | `UPPER_SNAKE`, grouped by prefix | `AUTH_ISSUER`, `DATABASE_URL` |

### API and database

| Thing | Style | Example |
|---|---|---|
| API paths | lowercase, plural nouns, no verbs | `/products/{id}/stock` |
| JSON fields | `camelCase` | `pricePaise` |
| Query parameters | `camelCase` | `minPrice` |
| Error codes | `kebab-case` | `sold-out`, `category-not-empty` |
| Events | `noun.past-verb`, lowercase | `order.paid`, `stock.low` |
| Tables | `snake_case`, plural | `stock_movements` |
| Columns | `snake_case` | `on_hand`, `created_at` |
| Indexes | `idx_<table>_<columns>` | `idx_products_status_created_at` |
| Migrations | timestamp + short action | `0003_add_reservations.sql` |

### DevOps

| Thing | Style | Example |
|---|---|---|
| Repos | `kartstack-<name>` | `kartstack-web-app` |
| Branches | `type/short-description` | `feat/stock-reserve`, `fix/slug-collision` |
| Docker images | `ghcr.io/nitish7209/<repo>` | `ghcr.io/nitish7209/kartstack-catalog-service` |
| GitHub workflow files | `kebab-case.yml`, reusable ones end in `-wc` | `node-ci-wc.yml`, `promote.yml` |
| Workflow jobs and steps | `kebab-case` jobs, sentence-case steps | job `build`, step `Verify signature` |
| Kubernetes resources | `kebab-case`, named after the service | `catalog-service` |
| Kubernetes namespaces | the environment | `dev`, `staging`, `prod` |
| Kubernetes labels | standard `app.kubernetes.io/*` | `app.kubernetes.io/name: catalog-service` |
| Terraform files | `kebab-case.tf`, one topic each | `github-oidc.tf` |
| Terraform resources, variables, outputs | `snake_case` | `aws_iam_role.github_apply` |
| Terraform resource names | what it is, never `this` or `main` for more than one | `aws_sqs_queue.order_events` |
| AWS resources | `kartstack-<env>-<thing>` | `kartstack-prod-order-events` |
| YAML keys | follow the tool: `camelCase` for Kubernetes, `snake_case` for workflow inputs | `maxReplicas`, `coverage_min` |
| Makefile targets | `kebab-case` verbs | `make up`, `make new-service` |

## 4. Comments
- One line above every function and every API route, saying **what** it does, not how.
- Add a comment inside only when the reason is not obvious.

```ts
// Reserves stock for an order, or fails if any item is sold out.
export async function reserve(db: Db, input: ReserveInput) { ... }
```

## 5. Tests
- Write the failing test first. Run it and see it fail. Then write the code.
- Every function and route gets a happy path, a bad input case and an edge case.
- Database tests use a real Postgres (Testcontainers), not mocks.
- Fix flaky tests. Never retry them to hide the problem.

## 6. Code quality
- TypeScript `strict`. No `any`. Validate all input with zod.
- Lint, typecheck and tests must all pass before every commit.
- Small functions with one job. No dead code and no commented-out code.

## 7. Git
- Commit titles: `type(scope): Subject`, with an uppercase subject. Types: `fix|feat|docs|ci|chore|refactor|style`.
- One task, one commit. Use `feat!` for a breaking change.
- Ask before pushing, creating repos or making anything public.
- Tell the owner about any AWS cost before creating paid resources.

## 8. Documentation
- Every new env var goes in `.env.example` and the README.
- Every repo's README says what it does and how to run it.
- Folder layouts are in `STRUCTURE.md`. Follow them, and update that file when a layout changes.
- Explain new things in simple English: short sentences, and the "why" in one line.
