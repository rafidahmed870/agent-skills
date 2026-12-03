# Database Engineering

**Never force an ORM.** Detect the project's stack (`prisma`, `drizzle-orm`, `typeorm`, `@nestjs/typeorm`, `@mikro-orm/*`, `sequelize`, `mongoose`, raw `pg`) and follow it.

## Contents
- Choosing (new projects only)
- Prisma
- Drizzle
- TypeORM
- PostgreSQL practices
- Migrations
- Transactions
- Relations and N+1
- Indexing and query optimization
- Connection pooling
- Repository pattern
- Common mistakes

## Choosing (greenfield only; ask the user if they have a preference)

| ORM | Strengths | Watch out |
|---|---|---|
| Prisma | Excellent DX/types, migrations, simple API | Generated client, limited complex SQL (use `$queryRaw`/TypedSQL), deployment needs engine/driver adapter consideration |
| Drizzle | SQL-like, lightweight, schema in TS, great types | Newer ecosystem, you write more SQL-ish code; no official Nest module (write a provider) |
| TypeORM | Official `@nestjs/typeorm`, decorators, mature | Weaker typing, quirks with relations/migrations; avoid `synchronize` in prod |

## Prisma

```ts
// utils/prisma/prisma.service.ts (or follow project location)
@Injectable()
export class PrismaService extends PrismaClient implements OnModuleInit, OnModuleDestroy {
  async onModuleInit() { await this.$connect(); }
  async onModuleDestroy() { await this.$disconnect(); }
}
```
Newer Prisma versions (generator `prisma-client`, driver adapters, e.g. `@prisma/adapter-pg`) change import paths and construction - check the project's Prisma version and generator config before writing code. Use `select`/`include` deliberately; `prisma migrate dev` (dev), `prisma migrate deploy` (CI/prod); never `migrate dev`/`db push` against prod. Handle `PrismaClientKnownRequestError` codes (`P2002` unique → 409, `P2025` not found → 404).

## Drizzle

```ts
export const DRIZZLE = Symbol('DRIZZLE');
{ provide: DRIZZLE, inject: [ConfigService], useFactory: (c: ConfigService) =>
    drizzle({ client: new Pool({ connectionString: c.getOrThrow('database.url') }), schema }) }
// consumer: constructor(@Inject(DRIZZLE) private db: NodePgDatabase<typeof schema>) {}
```
Schema in TS (`pgTable`), `drizzle-kit generate` → review SQL → `drizzle-kit migrate` (or programmatic `migrate()` in a deploy step). Close the pool on shutdown. Keep the DB type exported for typing.

## TypeORM

```ts
TypeOrmModule.forRootAsync({
  inject: [ConfigService],
  useFactory: (c: ConfigService) => ({
    type: 'postgres',
    url: c.getOrThrow('database.url'),
    autoLoadEntities: true,
    synchronize: false,
    migrations: ['dist/database/migrations/*.js'],
    migrationsRun: false,
  }),
})
// feature: TypeOrmModule.forFeature([User]); inject @InjectRepository(User)
```
CLI migrations need a standalone `DataSource` file. `synchronize: true` only for throwaway local dev.

## PostgreSQL practices

- UUIDv7/ULID or bigint identity keys (random UUIDv4 PKs fragment indexes at scale); `timestamptz` for times; `numeric` for money (or integer minor units) - never float.
- Constraints in the DB: `NOT NULL`, `UNIQUE`, `CHECK`, FKs with deliberate `ON DELETE`. Don't rely on app-level checks alone.
- Soft delete only when required (adds filter burden; partial unique indexes `WHERE deleted_at IS NULL`).
- Normalize by default; `jsonb` for genuinely semi-structured data, index with GIN when queried.
- Multi-tenancy: tenant column + composite indexes; consider row-level security.

## Migrations

- Always versioned and committed; generated SQL reviewed by a human.
- Run as an explicit deploy step (CI job / init container / release command), **not** on every app instance boot at scale.
- Backward-compatible (expand → migrate → contract) so old and new app versions overlap safely during rolling deploys: add nullable column → backfill → enforce; rename = add+copy+drop over releases.
- Large tables: `CREATE INDEX CONCURRENTLY`, batched backfills, avoid long locks; set `lock_timeout`.
- Seeds: idempotent; separate dev seeds from required reference data.

## Transactions

Group operations that must succeed together. Don't call external services/slow work inside.

```ts
// Prisma
await this.prisma.$transaction(async (tx) => {
  const order = await tx.order.create({ data });
  await tx.stock.update({ where: { sku }, data: { qty: { decrement: n } } });
});
// Drizzle
await this.db.transaction(async (tx) => { await tx.insert(orders).values(v); });
// TypeORM
await this.dataSource.transaction(async (em) => { await em.save(order); });
```
To compose across services, pass the transaction client/EntityManager as a parameter (or use CLS-based transaction propagation such as `@nestjs-cls/transactional` if the project already uses it). Choose isolation levels deliberately; use `SELECT ... FOR UPDATE`/atomic updates (`qty = qty - 1 WHERE qty >= 1`) to prevent lost updates; handle serialization-failure retries. For "write DB + publish event" atomically use the **transactional outbox** pattern rather than hoping both succeed.

## Relations and N+1

N+1 = one query per row in a loop. Use eager loading in a single query (`include`, `with`, `relations`/`leftJoinAndSelect`) or batched `IN` queries. Don't over-include (cartesian blowups): select needed columns, paginate children. Log queries in dev to spot repeated patterns.

## Indexing and query optimization

- Index FKs, filter and sort columns, and unique business keys; composite index order = equality columns first, then range/sort.
- Partial indexes for hot subsets; covering indexes (`INCLUDE`) for read-heavy paths; trigram/GIN for text search.
- Verify with `EXPLAIN (ANALYZE, BUFFERS)`; watch seq scans on big tables, sort spills.
- Prefer keyset pagination for large tables; avoid `SELECT *`; avoid `OFFSET` deep pages; use `count` sparingly (estimates or omit).
- Each index slows writes and uses space - add based on real queries.

## Connection pooling

Total connections = instances × pool size ≤ Postgres `max_connections` (minus headroom). Typical pool 10-20 per instance. Serverless/many instances → PgBouncer (transaction mode; Prisma needs `pgbouncer=true` param, avoid session features like advisory locks/prepared statements issues) or provider pooler. Set connection/idle/statement timeouts. Close pools on shutdown. Use a direct (non-pooled) URL for migrations.

## Repository pattern

Use when: complex reusable queries, need to isolate ORM for unit tests, multiple data sources. Skip when it would be a thin passthrough over Prisma/Drizzle (they are already query-builders; mock the client or use a test DB). With TypeORM, `@InjectRepository` already is the repository. Keep repositories free of business rules and HTTP concerns.

## Testing DB code

Prefer real Postgres (Testcontainers/docker-compose) for integration tests over SQLite/mocks; reset via transactions/truncate. See testing.md.

## Common mistakes

- `synchronize: true` / `db push` in production; running migrations from every pod simultaneously.
- Missing indexes on FKs; N+1 loops; unbounded `findMany`.
- Floats for money; naive timestamps.
- Returning ORM entities directly (leaks columns).
- Transactions with network calls inside; swallowing transaction errors.
- Creating a new ORM client per request; forgetting to close connections.
- Switching ORM/DB without explicit user approval.

