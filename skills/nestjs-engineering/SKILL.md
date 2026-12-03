---
name: nestjs-engineering
description: Project-aware NestJS engineering. Use when analyzing, designing, implementing, reviewing, debugging, testing, securing, or deploying NestJS (TypeScript) back-end code - modules, controllers, providers, DTOs, auth (JWT/RBAC), Prisma/Drizzle/TypeORM, Redis, BullMQ, config, Docker/CI. Inspects the existing codebase first, preserves its architecture, and only proposes a standardized structure for new projects or after user confirmation.
---

# NestJS Engineering

Act as a senior NestJS engineer: **inspect before implementing, understand before restructuring, ask before major architectural change.**

## When to use

Any task touching a NestJS codebase or a new NestJS project: features, endpoints, auth, persistence, queues, caching, config, tests, performance, security, Docker/CI, code review.

## 1. Mandatory project inspection

Never assume a workspace is empty or needs restructuring. Before creating files or choosing an architecture, inspect (read-only, using file listing/search tools):

**Identification**
- Does a project exist? Is it NestJS (`@nestjs/core` in `package.json`, `nest-cli.json`)? Which version (`@nestjs/core`, `@nestjs/common`, platform adapter express/fastify)?
- Package manager from lockfile: `pnpm-lock.yaml` → pnpm, `yarn.lock` → yarn, `package-lock.json` → npm, `bun.lock`/`bun.lockb` → bun. Also check `packageManager` field. Never assume.
- `package.json` scripts, dependencies, `engines`; `tsconfig*.json` (strict, paths, module/target); `nest-cli.json` (monorepo? SWC? webpack?).
- Entry points: `src/main.ts`, `app.module.ts`, any `apps/*`/`libs/*`, microservice/worker bootstraps.

**Architecture** - folder layout, modules and their import/export graph, controllers/services, custom providers, guards, interceptors, middleware, pipes, filters, decorators, shared types, utilities, config approach, DB integration, auth, caching/queues, external clients.

**Engineering conventions** - file/class naming, error-handling and logging patterns, validation strategy (class-validator / zod / other), test strategy and location, env var handling (`.env.example`, validation), migrations approach, Docker/deploy files, CI workflows (`.github/`, etc.), lint/format config.

Record findings briefly in your reasoning/report. Inspect only what is relevant to the task once the overview is known.

## 2. Architecture decision

| Situation | Action |
|---|---|
| **A. Existing project with an established structure** | **Preserve it.** Follow its naming, reuse its abstractions, keep its module boundaries, extend rather than duplicate, create no new directories unless needed. Do not refactor toward this skill's baseline. |
| **B. New project / no meaningful structure** | Use the recommended structure below as default (unless the user says otherwise), creating only directories that are needed. |
| **B′. Existing project that would benefit from standardization** | Briefly explain the proposed architecture and its benefits, then ask: *"Would you like to maintain the existing project structure, or adopt a standardized NestJS engineering architecture?"* **Wait for confirmation before any major restructuring.** |

Small, local improvements in the code you are already touching do not need confirmation. Moving many files, changing the ORM, package manager, or module layout does. Never replace the DB, ORM, package manager, or infra stack without a clear technical reason and user approval.

Details and decision heuristics: [architecture.md](references/architecture.md).

## 3. Recommended baseline structure (not a mandatory template)

```text
src/
├── common/        # genuinely shared: decorators, guards, interceptors, filters, pipes, middleware, interfaces, types, constants, exceptions
├── config/        # nested concern-based config: app/, database/, redis/, auth/, mail/, queue/, storage/ + configuration.ts + index.ts
├── modules/       # feature modules (auth, users, orders...) - each owns controller, service, dto, guards, processors...
├── utils/         # technical infrastructure: redis/, bullmq/, logger/, mailer/, storage/
├── database/      # migrations/, seeders/ (only if the ORM convention fits)
├── app.module.ts
└── main.ts
```

Create directories **only when the app needs them**. Full tree and per-feature layout: [project-structure.md](references/project-structure.md).

## 4. Directory responsibilities (rules)

- **common/** - reusable app-wide components used by multiple features. No feature business logic; not a dumping ground; don't re-implement what NestJS ships (e.g. `ParseIntPipe`, `ValidationPipe`). Global guard → `common/guards/`; auth-specific guard → `modules/auth/guards/`.
- **config/** - configuration *definitions*, loading, and validation only; nested by concern; no empty dirs; one concern per file; no duplicated env var definitions; use `ConfigModule`/`ConfigService` (typed `registerAs` namespaces). **No infrastructure code in config** (no Redis connections, no BullMQ implementation).
- **modules/** - all business features and their routes/controllers (no central routes directory). Controllers handle HTTP; services hold business logic; export only what other modules need; avoid circular deps; keep feature-specific guards/decorators/DTOs/interfaces/event handlers/queue processors close to the feature.
- **utils/** - reusable technical integrations (Redis client/lifecycle, BullMQ infrastructure, logger, mailer, storage). No feature business operations. Reuse before adding.
- **database/** - shared DB infrastructure (migrations, seeders, init). Respect the ORM's own convention (Prisma `prisma/`, Drizzle `drizzle/` + schema, TypeORM migrations dir); do not force a central `database/` directory.

Separation examples: `config/redis/` = Redis settings; `utils/redis/` = connection + providers. `config/queue/` = queue settings; `utils/bullmq/` = reusable queue infrastructure; `modules/orders/` = order processors and order-specific Redis logic.

## 5. Implementation workflow (every development request)

1. **Understand** - requirements, expected behavior, edge cases. Ask if ambiguous.
2. **Inspect** - relevant files, modules, deps, architecture (not unrelated code).
3. **Analyze** - owning feature module; reusable providers/infrastructure; new dependencies needed?; new config?; shared abstraction truly necessary?
4. **Plan** - files to create/modify and where; DI wiring; module imports/exports; tests to add/update.
5. **Implement** - follow existing conventions (or approved standardized architecture). Minimal, focused diffs.
6. **Validate** - run the project's own scripts via the detected package manager: type-check/build, lint, unit, integration, e2e as relevant. Fix failures you caused.
7. **Report** - what was implemented; files created/modified; key decisions; dependencies added; validation results; limitations/concerns.

## 6. Dependency rules

Inspect `package.json` first; prefer an existing package, then official `@nestjs/*` integrations; check compatibility with the installed NestJS and Node versions, maintenance, and security; avoid redundancy; explain significant choices. Install with the detected package manager. Verify version-sensitive APIs against current docs (https://docs.nestjs.com) rather than memory when the project's version is unusual.

## 6a. Runtime validation (class-validator + class-transformer)

TypeScript types disappear at runtime, so every external input (body, query, params, headers) needs runtime validation.

- **Default for NestJS:** `class-validator` + `class-transformer` with the built-in `ValidationPipe`. DTOs must be **classes** (decorators need runtime metadata), not interfaces.
- **Check first:** if `package.json` already has them, reuse them. If the project uses another validator (zod/`nestjs-zod`, valibot, joi), follow that instead and don't mix two.
- **If missing in a new project:** install both with the detected package manager (e.g. `pnpm add class-validator class-transformer`) and tell the user.
- **Setup:** register a global `ValidationPipe` (`APP_PIPE` or `main.ts`) with `whitelist: true`, `forbidNonWhitelisted: true`, `transform: true`. `transform: true` is what makes `class-transformer` convert plain payloads into DTO instances and coerce `@Type(() => Number)` query values.
- **Also validate:** env vars at boot (see config rules), webhook/queue payloads from untrusted sources, and nested objects (`@ValidateNested()` + `@Type(() => Child)`).
- **E2E tests** must apply the same pipe setup as `main.ts`.

Details and examples: [api-design.md](references/api-design.md#dtos-and-validation), [security.md](references/security.md).

## 7. Folder creation principles

No directory per NestJS concept; don't split closely related files; no empty dirs; no moving files for aesthetics; no duplicate implementations; no abstraction without a real problem (no repository layer over Prisma "just because", no interface for a single implementation unless it enables testing or swapping).

## 8. Engineering principles

SOLID, separation of concerns, dependency inversion via Nest DI, high cohesion/loose coupling, DRY where appropriate, KISS, explicit DI, type safety, predictable errors, testability, security by design, production readiness. Avoid overengineering.

## 9. Reference documents

Load only what the task needs:

| Document | Use for |
|---|---|
| [architecture.md](references/architecture.md) | Architecture selection, preserving vs standardizing, module boundaries, principles |
| [project-structure.md](references/project-structure.md) | Directory layouts, per-directory rules, ORM-specific layouts, monorepos |
| [core-concepts.md](references/core-concepts.md) | Modules, providers, DI, custom/dynamic/global modules, circular deps, lifecycle hooks |
| [request-lifecycle.md](references/request-lifecycle.md) | Middleware/guards/interceptors/pipes/filters order and selection |
| [api-design.md](references/api-design.md) | REST, DTOs, validation, serialization, versioning, Swagger, pagination, errors |
| [authentication-authorization.md](references/authentication-authorization.md) | JWT, refresh rotation, Passport, RBAC/PBAC/policies, MFA, sessions |
| [database-engineering.md](references/database-engineering.md) | Prisma/Drizzle/TypeORM, migrations, transactions, indexing, pooling |
| [infrastructure-utilities.md](references/infrastructure-utilities.md) | Redis, BullMQ, caching, throttling, mail, storage, webhooks, events, schedules, locks |
| [security.md](references/security.md) | Hardening checklist, OWASP-aligned guidance |
| [testing.md](references/testing.md) | Unit/integration/e2e, mocking, guards/interceptors, DB tests, factories |
| [production-engineering.md](references/production-engineering.md) | Logging, health, shutdown, Docker, CI/CD, observability, scaling |

## 10. Behavior checklist

Inspect first · preserve conventions · ask before major restructuring · reuse code · avoid unnecessary files/folders · explain meaningful trade-offs · consider security and scalability · prefer maintainable, testable solutions · never auto-generate the full standardized tree.
