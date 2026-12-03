# Production Engineering

Reuse the project's existing Docker/CI/observability setup; extend rather than replace.

## Contents
- Environment management
- Structured logging
- Health checks
- Graceful shutdown
- Docker
- CI/CD
- Observability: metrics and tracing
- Performance optimization
- Scalability
- Deployment strategies
- Common mistakes

## Environment management

- 12-factor: config via environment; typed namespaces in `config/`; validation at boot (fail fast).
```ts
// config/app/app.validation.ts (class-validator or zod/joi - follow the project)
export function validateEnv(raw: Record<string, unknown>) {
  const env = plainToInstance(EnvVars, raw, { enableImplicitConversion: true });
  const errors = validateSync(env, { skipMissingProperties: false });
  if (errors.length) throw new Error(errors.toString());
  return env;
}
```
- Commit `.env.example`; real env from the platform/secret manager. Separate `NODE_ENV` behavior (log level, Swagger, error detail) from config values. Don't read `process.env` throughout code - inject `ConfigService` (`getOrThrow` for required keys).

## Structured logging

- JSON logs to stdout with level, timestamp, request ID, user/tenant ID, route, duration, error stack. Let the platform ship them.
- Options: Nest built-in `Logger` with `ConsoleLogger({ json: true })` (recent versions), or `nestjs-pino` (`LoggerModule.forRoot`, `pino-http`, `redact: ['req.headers.authorization', 'req.headers.cookie', '*.password']`). Use `app.useLogger(app.get(Logger))` with `bufferLogs: true`.
- Correlation: generate/propagate `x-request-id` (middleware/pino `genReqId`), include in queue job data to trace async flows. `nestjs-cls` for ALS context.
- Levels: `error` (actionable), `warn`, `info` (business events), `debug` (off in prod). Never log secrets/PII. Pretty-print only in dev. Logger implementation in `utils/logger/` if custom.

## Health checks

`@nestjs/terminus`:
```ts
@Controller('health')
export class HealthController {
  constructor(private health: HealthCheckService, private db: PrismaHealthIndicator /* or TypeOrmHealthIndicator / custom */, private http: HttpHealthIndicator) {}
  @Get('live')  @HealthCheck() live()  { return this.health.check([]); }
  @Get('ready') @HealthCheck() ready() { return this.health.check([() => this.db.pingCheck('db', this.prisma, { timeout: 500 }), () => this.redisIndicator.isHealthy('redis')]); }
}
```
- **Liveness**: process is up (no dependency checks, or restarts would cascade). **Readiness**: dependencies reachable; gates traffic. Add startup probe for slow boots. Exclude from auth/throttling/global prefix; keep lightweight; custom indicators for Redis/queues.

## Graceful shutdown

```ts
app.enableShutdownHooks();   // handles SIGTERM/SIGINT → lifecycle hooks
```
- On SIGTERM: stop accepting new connections, finish in-flight requests, close DB/Redis/queue workers (`onModuleDestroy`/`onApplicationShutdown`), then exit. Workers: `await worker.close()` waits for the active job.
- Align timeouts: orchestrator `terminationGracePeriodSeconds` > app drain time; readiness flips to failing first (preStop sleep) so the LB drains.
- Run the Node process as PID 1 correctly: `CMD ["node", "dist/main.js"]` (not `npm start`, which swallows signals) or use `tini`/`--init`.

## Docker

Multi-stage, non-root, small, reproducible. Adapt install commands to the detected package manager (below: pnpm example).

```dockerfile
# syntax=docker/dockerfile:1
FROM node:22-alpine AS base
WORKDIR /app
RUN corepack enable

FROM base AS deps
COPY package.json pnpm-lock.yaml ./
RUN --mount=type=cache,target=/root/.local/share/pnpm/store pnpm install --frozen-lockfile

FROM deps AS build
COPY . .
RUN pnpm build && pnpm prune --prod

FROM node:22-alpine AS runtime
ENV NODE_ENV=production
WORKDIR /app
COPY --from=build --chown=node:node /app/node_modules ./node_modules
COPY --from=build --chown=node:node /app/dist ./dist
COPY --chown=node:node package.json ./
USER node
EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=3s CMD node -e "fetch('http://localhost:3000/health/live').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"
CMD ["node", "dist/main.js"]
```
Use the Node LTS matching `engines`. Add `.dockerignore` (node_modules, dist, .git, .env). Prisma: run `prisma generate` in build and ensure engines/binaries target the runtime OS (alpine/openssl). `docker-compose` for local Postgres/Redis (+ healthchecks). Pin image versions; scan images (Trivy). Don't run migrations in the Dockerfile; run as a release step.

## CI/CD

Pipeline stages (adapt to the existing workflow, e.g. GitHub Actions): install with frozen lockfile (cache the store) → lint → type-check/build → unit tests → integration/e2e (services: postgres, redis) → dependency audit → build & scan image → push → deploy. Run migrations as a separate gated step before rolling out (backward-compatible migrations). Use environment-specific secrets, protected branches, required checks; version images by commit SHA.

## Observability: metrics and tracing

- **Metrics**: Prometheus (`prom-client`, e.g. `@willsoto/nestjs-prometheus`) or OpenTelemetry metrics. RED per route (rate, errors, duration histogram), plus event-loop lag, heap, GC, DB pool usage, queue depth/failed/latency, cache hit ratio. Alert on SLOs, not just resources. Protect `/metrics` (internal network/auth).
- **Tracing**: OpenTelemetry Node SDK (`@opentelemetry/sdk-node`, auto-instrumentations for http/express/pg/ioredis/etc.), **initialized before the app imports** (separate `tracing.ts` required first via `--require`/top of `main.ts`). Propagate W3C `traceparent`, including through BullMQ job data; export OTLP to a collector. Put trace/span IDs in logs. Sample in high-traffic systems.
- Error tracking: Sentry or similar with PII scrubbing.

## Performance optimization

- Measure first (profiling, clinic.js, APM, `EXPLAIN`). Fix the DB first: indexes, N+1, pagination, select only needed columns.
- Choose Fastify adapter (`@nestjs/platform-fastify`) for throughput only when the ecosystem fits (don't migrate an existing Express app casually).
- Compression at the proxy (or `compression` middleware); HTTP keep-alive; cache hot reads (Redis/HTTP cache headers/ETag).
- Never block the event loop: offload CPU-bound work to worker threads/queues; avoid sync fs/crypto in request path; stream large payloads.
- Avoid request-scoped providers on hot paths; use SWC builds for faster compile/startup; lazy-load rarely-used modules (`LazyModuleLoader`) mainly for serverless cold starts.
- Bound concurrency to downstreams (timeouts, bulkheads, pooling).

## Scalability

- Stateless instances: no in-memory sessions/caches/rate-limit counters/cron-singletons - use Redis/DB.
- Horizontal scale API replicas behind a LB; scale workers separately by queue depth; scale DB via read replicas, pooling, partitioning, caching.
- Separate process roles from one codebase: `api`, `worker`, `scheduler` entrypoints.
- Idempotency + retries everywhere asynchronous; backpressure via queue limits/rate limiting.
- Modular monolith first; extract services when team/scaling boundaries demand it.

## Deployment strategies

| Strategy | Use |
|---|---|
| Rolling | Default (k8s/ECS); requires backward-compatible migrations and readiness probes |
| Blue/green | Fast rollback, double capacity; DB must support both versions |
| Canary | Gradual traffic shift with metric gates for risky changes |
| Feature flags | Decouple deploy from release |
Always keep a rollback path (previous image + forward-fix migrations; avoid destructive down-migrations).

## Common mistakes

- Logging with `console.log` unstructured; logging secrets.
- Liveness probes that check the DB (cascading restarts).
- Missing `enableShutdownHooks()`; `npm start` as container CMD; dropped jobs on deploy.
- Running as root; shipping devDependencies and `.env` in images.
- Auto-running migrations from every replica; destructive migrations in one step.
- In-memory state with multiple replicas.
- Tracing initialized after instrumented modules load.
- No resource limits or DB pool sizing aligned with replica count.

