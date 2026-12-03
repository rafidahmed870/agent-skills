# Project Structure

The baseline below is **recommended, not mandatory**. Create directories only when the app needs them. Never create empty directories or placeholder files.

## Contents
- Baseline tree
- common/
- config/
- modules/
- utils/
- database/
- ORM-specific layouts
- Monorepos
- Naming conventions
- Growth path

## Baseline tree

```text
src/
├── common/
│   ├── decorators/  guards/  interceptors/  filters/  pipes/
│   ├── middleware/  interfaces/  types/  constants/  exceptions/
├── config/
│   ├── app/        app.config.ts, app.validation.ts
│   ├── database/   database.config.ts
│   ├── redis/      redis.config.ts
│   ├── auth/       auth.config.ts
│   ├── mail/       mail.config.ts
│   ├── queue/      queue.config.ts
│   ├── storage/    storage.config.ts
│   ├── configuration.ts
│   └── index.ts
├── modules/
│   ├── auth/   (module, controller, service, guards/, strategies/, decorators/, dto/, interfaces/, services/)
│   ├── users/  (module, controller, service, dto/, interfaces/, services/)
│   └── ...
├── utils/      redis/  bullmq/  logger/  mailer/  storage/
├── database/   migrations/  seeders/
├── app.module.ts
└── main.ts
```

A small project may only need `modules/users/`, `config/`, and `main.ts`. That is correct.

## common/

Reusable, app-wide pieces used by **multiple** features.

| Put here | Not here |
|---|---|
| `AllExceptionsFilter`, `LoggingInterceptor`, `TransformInterceptor` | Order-specific serialization |
| `@CurrentUser()`, `@Public()` if used app-wide | `@OrderOwner()` (→ `modules/orders/decorators/`) |
| `PaginationQueryDto`, `ApiPaginatedResponse` | Users-only DTOs |
| `JwtAuthGuard` registered globally (or in `modules/auth/guards/` if auth owns it - pick one and be consistent) | `StripeWebhookGuard` (→ payments) |
| Shared `Result`/`PaginatedResult` types, constants | Business rules |

Rules: move into `common/` only when a second feature needs it; don't duplicate Nest built-ins; no dumping ground; no imports from `modules/`.

## config/

Definitions, loading, validation. Nested by concern.

```ts
// config/redis/redis.config.ts
import { registerAs } from '@nestjs/config';

export default registerAs('redis', () => ({
  host: process.env.REDIS_HOST ?? 'localhost',
  port: parseInt(process.env.REDIS_PORT ?? '6379', 10),
  password: process.env.REDIS_PASSWORD,
  db: parseInt(process.env.REDIS_DB ?? '0', 10),
}));
```

```ts
// config/configuration.ts  (aggregates namespaces)
import appConfig from './app/app.config';
import databaseConfig from './database/database.config';
import redisConfig from './redis/redis.config';
export default [appConfig, databaseConfig, redisConfig];
```

```ts
// app.module.ts
ConfigModule.forRoot({
  isGlobal: true,
  load: configuration,
  validate: validateEnv, // from config/app/app.validation.ts
  cache: true,
});
```

Rules: one concern per directory/file; define each env var once; validation centralized (or grouped per concern) and fails fast at boot; no connection code; no empty folders - create `config/mail/` only when mail exists. If the project uses a flat `config/` or a different loader, follow it. See also production-engineering.md (environment management) and security.md (secrets).

## modules/

Feature-oriented; each feature owns its controller (routes), service, DTOs, feature guards/decorators/interfaces, event handlers, and queue processors.

```text
modules/orders/
├── orders.module.ts
├── orders.controller.ts
├── orders.service.ts
├── dto/                 create-order.dto.ts, order-query.dto.ts, order-response.dto.ts
├── entities/ | schema    (only if the ORM uses them)
├── processors/          order-fulfillment.processor.ts   (BullMQ consumer, uses utils/bullmq infra)
├── listeners/           order-created.listener.ts
└── interfaces/
```

Rules: no central `routes/` directory; split folders only when a feature has several files of a kind (a single DTO can sit next to the controller); `services/` subfolder only when a feature has multiple helper services beyond the main one.

## utils/

Reusable technical infrastructure, no business operations.

```text
utils/
├── redis/    redis.module.ts, redis.service.ts, redis.constants.ts
├── bullmq/   bullmq.module.ts, queue.helpers.ts
├── logger/   logger.module.ts
├── mailer/   mailer.module.ts, mailer.service.ts, templates/
└── storage/  storage.module.ts, storage.service.ts, adapters/
```

Split: `config/redis/` (settings) vs `utils/redis/` (client, lifecycle `OnModuleDestroy`) vs `modules/orders/` (order-specific cache keys/logic). Same for BullMQ: infra in `utils/bullmq/`, processors in features.

If the project already uses `libs/`, `infrastructure/`, `shared/`, or `providers/` for this, **use that instead**.

## database/

Shared DB infra (migrations, seeders, init) when the ORM convention fits. Don't force it.

## ORM-specific layouts

| ORM | Typical layout | Notes |
|---|---|---|
| Prisma | `prisma/schema.prisma`, `prisma/migrations/`, `prisma/seed.ts`; `PrismaService` in `utils/prisma/` or `database/` | Generated client; keep `PrismaService` a single injectable |
| Drizzle | `drizzle.config.ts`, schema in `src/database/schema/*.ts`, SQL migrations in `drizzle/` | DB provider via injection token |
| TypeORM | entities in feature folders (`*.entity.ts`), `src/database/migrations/`, data source file for CLI | `synchronize: false` in prod |
| MikroORM/Sequelize/Mongoose | follow their conventions | schemas next to features |

## Monorepos

Nest CLI monorepo: `apps/<app>/src`, `libs/<lib>/src`, aliases in `tsconfig.json`/`nest-cli.json`. Shared `common`/`utils`/`config` pieces become libs. Apply the same responsibility rules per app. Don't convert a single app into a monorepo unprompted.

## Naming conventions (Nest defaults; follow the project if different)

- Files: kebab-case with suffix - `create-user.dto.ts`, `users.service.ts`, `jwt-auth.guard.ts`, `roles.decorator.ts`, `http-exception.filter.ts`.
- Classes: PascalCase with suffix - `UsersService`, `JwtAuthGuard`.
- Tests: `*.spec.ts` beside source; e2e in `test/*.e2e-spec.ts`.
- One primary class per file; a feature's barrel `index.ts` only if the project already uses them.

## Growth path

Start flat → feature folders → extract `common`/`utils` when reuse appears → libs/microservice only with a concrete scaling/ownership need.

