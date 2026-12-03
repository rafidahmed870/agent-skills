# Architecture Selection and Principles

## Contents
- Decision process
- Recognizing an "established" architecture
- Preserving an existing architecture
- Proposing standardization
- Module boundary design
- Layering and dependency direction
- Principles and anti-overengineering
- Common mistakes

## Decision process

1. Inspect (see SKILL.md §1). Gather: layout style (feature-based, layer-based, hybrid), module graph, ORM, config approach, conventions.
2. Classify:
   - **Established** → preserve (Scenario A).
   - **Empty / greenfield** → use the recommended baseline, creating only needed directories.
   - **Chaotic / inconsistent** (e.g. everything in `app.service.ts`, no modules) → explain, propose, **ask**.
3. For anything beyond local changes, state the plan and trade-offs first.

## Recognizing an established architecture

Treat as established if there are several feature modules with consistent naming and a discernible pattern, even if it differs from the baseline. Examples that are all legitimate:

| Style | Looks like | Guidance |
|---|---|---|
| Feature-based | `src/users/users.module.ts` (no `modules/` folder) | Add new features alongside; don't introduce `modules/` |
| Layer-based | `src/controllers/`, `src/services/` | Follow it; suggest feature modules only if asked |
| Clean/hexagonal | `domain/`, `application/`, `infrastructure/` | Respect port/adapter boundaries; do not flatten |
| DDD + CQRS | `commands/`, `queries/`, `@nestjs/cqrs` | Use handlers, not services, for that feature |
| Monorepo | `apps/*`, `libs/*` | Put shared code in `libs`, import via path aliases |

## Preserving an existing architecture

- Match file naming (`user.service.ts` vs `users.service.ts`), class naming, DTO suffixes, import style (aliases vs relative).
- Reuse existing base classes, decorators, response wrappers, exception types, logger, config accessors.
- Search for an existing utility before writing one (`grep` for the function name, concept, package).
- Keep module boundaries: if feature A talks to B through B's exported service, do that; do not reach into B's repository.
- Add to existing modules rather than creating new ones unless it is a new bounded feature.
- If you notice a problem outside scope, **report it**, don't fix it silently.

## Proposing standardization

Only for greenfield, chaotic, or when user asks. Message template:

> The project currently {observed structure}. I'd suggest a feature-oriented layout (`modules/` for features, `common/` for shared pieces, `config/` for typed configuration, `utils/` for infrastructure integrations). Benefits: clear ownership, easier testing, isolated infra. Would you like to maintain the existing project structure, or adopt a standardized NestJS engineering architecture?

Wait for the answer. If adopting, migrate incrementally (one feature per change), keep the build green after each step, avoid mixing refactors with behavior changes.

## Module boundary design

- A module = one cohesive capability (a bounded context slice), not one per entity by reflex.
- Public surface = `exports`. Everything else is private. Export services, not repositories/entities (unless ORM-module convention requires).
- Prefer depending on a narrow exported service rather than importing many modules.
- Cross-feature side effects: prefer events (`@nestjs/event-emitter`) or queues over direct calls when the caller shouldn't wait or know about the callee (e.g. `OrderCreated` → notifications).
- If A imports B and B imports A: extract the shared part to C, or use events; `forwardRef` is a last resort.

## Layering and dependency direction

```
Controller  →  Service (business logic)  →  Data access (ORM / repository)  →  DB
                 ↓
            Infrastructure providers (utils/*: cache, queue, mail, storage)
```

- Controllers: parse/validate input, call a service, shape the response. No business rules, no ORM calls.
- Services: business rules, orchestration, transactions. No `Request`/`Response` objects (keeps them reusable from queues/cron).
- Data access: direct ORM usage in services is fine for small features; extract a repository/query class when queries are complex, reused, or need isolation for tests.
- Infrastructure depends on config, never on features.
- Inward dependency: features depend on `common`/`utils`/`config`; those never import from `modules/`.

## Principles (applied pragmatically)

- **SRP**: split a service when it has several unrelated reasons to change, not by line count.
- **DIP**: depend on injected providers; use injection tokens + interfaces when swapping implementations is a real need (e.g. `StorageService` for S3/local).
- **KISS/YAGNI**: no generic base repositories, no factory-of-factories, no CQRS for CRUD.
- **DRY**: tolerate small duplication until the third occurrence and shared semantics are clear.
- **Type safety**: `strict` TS, typed config, typed DTOs, avoid `any`.
- **Predictable errors**: throw Nest `HttpException` subclasses (or domain exceptions mapped by a filter) consistently.

## Common mistakes

- Restructuring a working project to match this skill.
- Creating `common/` subfolders and files "just in case".
- Putting business logic in `common/` or `utils/`.
- Exporting every provider from every module.
- Global modules for everything (hides dependencies). Reserve `@Global()` for config/logger-like infrastructure.
- Mixing two competing patterns (e.g. adding repositories to a Prisma-in-service codebase for one feature).
- Introducing a new library when an existing one covers the need.

## Trade-offs

| Choice | Pros | Cons |
|---|---|---|
| Feature modules, services call ORM directly | Less code, fast | ORM coupling in business logic |
| Repository per feature | Testable, query isolation | Boilerplate, leaky if thin wrapper |
| Events between modules | Decoupling | Harder to trace; in-process events lost on crash (use a queue for durability) |
| Monolith modular | Simple deploy | Needs discipline on boundaries |
| Microservices | Independent scaling | Operational complexity; only with real need |

