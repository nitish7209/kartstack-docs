# Folder Structure

Why these layouts: **group by feature, not by file type.** Each feature folder holds everything it needs, so it's easy to find, test, and later move into its own service. A new feature is a new folder, and old folders don't change.

## Layers in a backend feature

| File | Job | May call |
|---|---|---|
| `routes.ts` | HTTP only: read the request, call the service, send the reply | `schemas`, `service` |
| `schemas.ts` | zod input and output shapes, which also make the OpenAPI file | nothing |
| `service.ts` | Business rules, such as "can't reserve more than is free" | `repo` |
| `repo.ts` | Database queries only | `db` |

Rule: routes never touch the database, and repos never contain business rules.

## Backend (catalog-service, order-service, notification-service)

```
kartstack-<service>/
├── src/
│   ├── main.ts               start the server and shut it down cleanly
│   ├── app.ts                build the app from its dependencies (easy to test)
│   ├── config.ts             the only place that reads env vars
│   ├── constants.ts          named business values
│   ├── db/                   client, schema, migrate, migrations/
│   ├── lib/                  shared helpers: errors, auth, cursor, slug
│   ├── health/               /livez and /readyz
│   ├── <feature>/            one folder per feature (categories, products, inventory)
│   │   ├── routes.ts
│   │   ├── schemas.ts
│   │   ├── service.ts
│   │   └── repo.ts
│   ├── events/               outbox, publishers, consumers (stage 5)
│   └── seed/                 demo data
├── test/
│   ├── helpers/              test database, tokens, app builder
│   └── <feature>.test.ts
├── scripts/                  dev tools (dev-token, write-openapi)
├── openapi.json              generated and committed
├── Dockerfile  docker-compose.yml  .dockerignore
├── .env.example  .nvmrc  .gitignore
├── package.json  tsconfig.json  eslint.config.js  vitest.config.ts
├── CLAUDE.md  README.md
└── .github/workflows/pipeline.yml
```

Scale rules:
- A feature imports other features only through their `service.ts`, never their `repo.ts`.
- Anything used by 2 or more features goes to `lib/`.
- A service owns its own database. No other service reads its tables.

## Frontend (web-app, admin-app)

```
kartstack-<app>/
├── src/
│   ├── main.tsx              start React
│   ├── app.tsx               providers and router
│   ├── config.ts             reads /config.json at startup
│   ├── routes/               one file per page, named for the URL
│   ├── features/             one folder per feature (cart, checkout, products)
│   │   └── <feature>/
│   │       ├── components/   pieces used only here
│   │       ├── hooks/        data and logic (useCart)
│   │       ├── api.ts        calls to the backend
│   │       └── types.ts
│   ├── components/           shared UI: Button, Input, Spinner, ErrorMessage
│   ├── api/
│   │   └── generated/        client made from openapi.json, never edited by hand
│   ├── auth/                 Auth0 login, token kept in memory
│   ├── lib/                  small helpers: format money, dates
│   └── styles/               global styles and design tokens
├── public/                   static files and config.json for local runs
├── e2e/                      Playwright tests
├── nginx/                    nginx.conf with security headers
├── Dockerfile  .env.example
├── package.json  tsconfig.json  vite.config.ts  eslint.config.js
├── CLAUDE.md  README.md
└── .github/workflows/pipeline.yml
```

Scale rules:
- `components/` must not import from `features/`. Features can import from `components/`.
- Each page has a loading, an empty and an error state.
- Unit tests sit next to the file they test (`Button.test.tsx`).

## actions (shared workflows)

```
kartstack-actions/
├── .github/
│   ├── workflows/            shared files end in -wc.yml, own files do not
│   ├── actions/              small composite actions (setup-node, trivy-scan)
│   └── dependabot.yml
├── test/sample-service/      tiny app used by self-test.yml
├── .releaserc.json
└── README.md  CLAUDE.md
```

## k8s-manifests (what runs where)

```
kartstack-k8s-manifests/
├── apps/
│   └── <service>/
│       ├── base/             deployment, service, config shared by all environments
│       └── overlays/
│           ├── dev/          only the differences: image digest, replicas, settings
│           ├── staging/
│           ├── prod/
│           └── eks/
├── platform/                 cluster-wide things: argocd/, kyverno/, ingress/, monitoring/
├── argocd/                   ApplicationSet: one app per service per environment
├── policies/                 Kyverno rules
├── tests/                    smoke/ and load/
├── kind/                     kind cluster config
├── .github/workflows/        deploy.yml, promote.yml, render-check.yml
├── Makefile                  make up, make down
└── README.md  CLAUDE.md
```

Scale rules:
- A new service is a new folder under `apps/`, and a new environment is a new folder under `overlays/`. Nothing else changes.
- `base/` holds what's the same everywhere. Overlays hold only what differs.
- Only `gitops-bot` commits image digests into `overlays/`.

## infra (Terraform)

```
kartstack-infra/
├── modules/                  small reusable pieces, each with main.tf, variables.tf, outputs.tf
│   ├── github-oidc-role/
│   ├── sqs-topic/
│   └── eks/
├── stacks/                   things you apply, each with its own state
│   ├── aws-base/             budget alert, state bucket, KMS, OIDC provider
│   ├── eks/                  VPC, cluster, nodes, Pod Identity, queues, S3
│   ├── auth0/                apps, API, post-login Action
│   └── github/               rulesets, environments, required checks
├── secrets/                  SOPS-encrypted files only
├── scripts/                  new-service scaffolding
├── .github/workflows/        plan on PR, eks-up.yml, eks-down.yml
├── .sops.yaml  .gitignore  Makefile
└── README.md  CLAUDE.md
```

Scale rules:
- Each stack has its own state, so a mistake in `eks/` can't break `github/`.
- Every module has variables with descriptions, outputs, and no hardcoded names.
- `*.tfstate`, `*.tfvars` with secrets, and `.terraform/` are in `.gitignore`.
- Run `terraform fmt` and `terraform validate` before every commit.

## YAML and workflow files

- Two-space indent, no tabs. Quote strings that could be read as numbers or booleans.
- One topic per file. Split a Kubernetes file when it passes about 100 lines.
- Every GitHub workflow starts with `permissions: {}` and each job asks only for what it needs.
- Every third-party action is pinned to a full commit SHA, with the version in a comment.
- Repeated logic goes into a shared `-wc.yml` workflow or a composite action, never copied.
