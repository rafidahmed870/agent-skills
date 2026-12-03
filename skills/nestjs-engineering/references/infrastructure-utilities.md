# Infrastructure and Utilities

Placement rule: **settings** in `config/<concern>/`, **reusable infrastructure** in `utils/<concern>/`, **feature-specific usage** (processors, cache keys, business operations) in `modules/<feature>/`. If the project already organizes this differently, follow it and reuse existing integrations.

## Contents
- Redis
- Caching
- BullMQ and background jobs
- Rate limiting
- Email
- File storage
- External API clients
- Webhooks
- Event-driven architecture
- Scheduled tasks
- Distributed locking
- Common mistakes

## Redis

Library: `ioredis` (common) or `redis`. Infrastructure in `utils/redis/`:

```ts
// utils/redis/redis.module.ts
export const REDIS_CLIENT = Symbol('REDIS_CLIENT');

@Global()
@Module({
  providers: [
    {
      provide: REDIS_CLIENT,
      inject: [ConfigService],
      useFactory: (c: ConfigService) => {
        const cfg = c.getOrThrow<RedisConfig>('redis');          // from config/redis/redis.config.ts
        return new Redis({ host: cfg.host, port: cfg.port, password: cfg.password, db: cfg.db, maxRetriesPerRequest: null /* only needed for BullMQ workers */ });
      },
    },
    RedisService,
  ],
  exports: [REDIS_CLIENT, RedisService],
})
export class RedisModule {}

@Injectable()
export class RedisService implements OnModuleDestroy {
  constructor(@Inject(REDIS_CLIENT) readonly client: Redis) {}
  async onModuleDestroy() { await this.client.quit(); }
}
```
Generic operations (get/set JSON with TTL, health ping) live here. **Order-specific keys/logic** (`order:{id}:summary`) live in `modules/orders/`. Always set TTLs, namespace keys (`app:feature:id`), avoid `KEYS` (use `SCAN`), keep values small. Use separate connections for pub/sub subscribers and for BullMQ (BullMQ manages its own connections from options).

## Caching

- Simple: `@nestjs/cache-manager` (`CacheModule.registerAsync`, `CacheInterceptor`, `@CacheTTL`). Version-sensitive: in recent versions (cache-manager v5+/v6+) **TTL is in milliseconds** and stores are Keyv-based (e.g. `@keyv/redis`) - check installed versions.
- `CacheInterceptor` only caches GET and keys by URL: unsafe for user-specific responses unless you customize `trackBy`. Prefer explicit caching in services.
- Patterns: **cache-aside** (read: cache → DB → populate; write: update DB → invalidate key). Prevent stampedes with a lock or stale-while-revalidate. Version keys or use tags for bulk invalidation. Never cache authorization decisions without short TTL/invalidation.
- Don't cache what you can't invalidate; measure before caching.

## BullMQ and background jobs

Use `@nestjs/bullmq` + `bullmq`. Use for: emails, webhooks delivery, report generation, media processing, retries, delayed/recurring work - anything slow, unreliable, or not needed to answer the request.

Infrastructure (`utils/bullmq/`): root module wiring connection from `config/queue` + `config/redis`, shared default job options, helpers.

```ts
// utils/bullmq/bullmq.module.ts
@Module({
  imports: [
    BullModule.forRootAsync({
      inject: [ConfigService],
      useFactory: (c: ConfigService) => ({
        connection: { host: c.getOrThrow('redis.host'), port: c.getOrThrow('redis.port'), password: c.get('redis.password') },
        defaultJobOptions: {
          attempts: 5,
          backoff: { type: 'exponential', delay: 1000 },
          removeOnComplete: { age: 3600, count: 1000 },
          removeOnFail: { age: 7 * 24 * 3600 },
        },
      }),
    }),
  ],
  exports: [BullModule],
})
export class BullmqModule {}
```

Feature usage (`modules/orders/`):

```ts
// orders.module.ts
BullModule.registerQueue({ name: ORDERS_QUEUE })

// processors/order-fulfillment.processor.ts
@Processor(ORDERS_QUEUE, { concurrency: 5 })
export class OrderFulfillmentProcessor extends WorkerHost {
  async process(job: Job<FulfillOrderData>) {
    switch (job.name) { case 'fulfill': return this.fulfill(job.data); }
  }
  @OnWorkerEvent('failed') onFailed(job: Job, err: Error) { /* log with job.id, attemptsMade */ }
}

// producer
await this.queue.add('fulfill', { orderId }, { jobId: `fulfill:${orderId}` }); // jobId = idempotency/dedup
```
Guidelines: jobs must be **idempotent** (at-least-once delivery); payloads small (IDs, not entities) and serializable; set attempts/backoff; dead-letter handling by inspecting failed jobs/alerts; separate worker processes (a Nest standalone app via `NestFactory.createApplicationContext`) for heavy workloads so API latency isn't affected; graceful shutdown closes workers; use `FlowProducer` for dependent jobs; repeatable jobs via job schedulers (`upsertJobScheduler`) in newer BullMQ. Monitor with Bull Board (protect behind auth). Set `maxmemory-policy noeviction` on the Redis used by queues.

## Rate limiting

`@nestjs/throttler`: **ttl is in milliseconds** in v5+.

```ts
ThrottlerModule.forRootAsync({
  inject: [ConfigService],
  useFactory: (c: ConfigService) => ({
    throttlers: [{ name: 'default', ttl: 60_000, limit: 100 }],
    storage: new ThrottlerStorageRedisService(c.getOrThrow('redis.url')), // @nest-lab/throttler-storage-redis; required for multi-instance
  }),
}),
{ provide: APP_GUARD, useClass: ThrottlerGuard }
// stricter: @Throttle({ default: { limit: 5, ttl: 60_000 } }) on login; @SkipThrottle() on health
```
Behind a proxy set `trust proxy` correctly or everyone shares one IP. Consider per-user/API-key trackers. Add gateway/WAF limits in addition.

## Email

Infrastructure in `utils/mailer/` (transport + template rendering behind a `MailerService.send({ to, template, context })`), config in `config/mail/`. Options: provider APIs (SES, Resend, SendGrid, Postmark) or SMTP via `nodemailer`/`@nestjs-modules/mailer`. **Send via queue** (BullMQ job) with retries - never inline in the request. Feature-specific emails (`sendOrderReceipt`) belong to the feature, calling the generic mailer. Escape template inputs; use a test/sandbox transport (Mailpit/MailHog) in dev; handle bounces/complaints webhooks.

## File storage

`utils/storage/` exposes an abstraction only if multiple backends are needed (local/S3). For S3-compatible: `@aws-sdk/client-s3` + presigned URLs so clients upload/download directly (keeps the API out of the data path):

```ts
const url = await getSignedUrl(this.s3, new PutObjectCommand({ Bucket, Key, ContentType, ContentLength }), { expiresIn: 300 });
```
Generate keys server-side (UUID + extension from validated type), never trust client filenames; set limits. See security.md for secure upload rules. Stream large files; don't buffer in memory.

## External API clients

Wrap each third-party API in its own injectable client (`modules/payments/stripe.client.ts` if feature-specific, `utils/` if generic). Use `@nestjs/axios` (`HttpModule`) or `fetch`/SDK. Requirements: base URL/keys from config, **timeouts**, retries with exponential backoff + jitter only on idempotent/safe failures, circuit breaker for critical dependencies (e.g. `opossum`), typed responses, mapped errors (don't leak upstream errors), correlation IDs, redacted logging.

## Webhooks

Inbound: verify the signature over the **raw body** (enable `rawBody: true` in `NestFactory.create`, read `req.rawBody`) with constant-time comparison and timestamp tolerance (replay protection); respond fast (2xx) and enqueue processing; dedupe by event ID (idempotency). Outbound: sign payloads (HMAC + timestamp), retry with backoff via queue, store delivery attempts, allow endpoint disable.

## Event-driven architecture

- In-process: `@nestjs/event-emitter` (`emitter.emit('order.created', payload)`, `@OnEvent('order.created')`). Good for decoupling modules in one process; **not durable** and listener errors need handling (`suppressErrors` option, async handlers).
- Durable/cross-service: BullMQ, or brokers via `@nestjs/microservices` (Redis, NATS, RabbitMQ, Kafka). Use outbox pattern for DB+event consistency. Define typed event classes/names as constants; version payloads.
- CQRS (`@nestjs/cqrs`) only when the domain justifies it.

## Scheduled tasks

`@nestjs/schedule` (`@Cron`, `@Interval`, `@Timeout`). Runs in **every instance** - duplicate execution when scaled. Mitigate: run schedulers in a single dedicated worker, use distributed lock (below), or use BullMQ job schedulers (single execution across workers). Keep jobs short and idempotent; name jobs; handle errors (a thrown error shouldn't crash the process).

## Distributed locking

Need: prevent concurrent execution of a critical section across instances (cron dedupe, cache stampede, one-time init). Options: PostgreSQL advisory locks (`pg_try_advisory_lock`), Redis `SET key token NX PX ttl` with token-checked release (Lua), or Redlock (`@sesamecare-oss/redlock`) for multi-node Redis. Always use a TTL, unique token, and design the operation as idempotent since locks can expire mid-work. Prefer DB constraints/atomic updates over locks when possible. Don't use locks as a correctness mechanism for money/stock without fencing/DB guarantees.

## Common mistakes

- Redis client created in multiple places; no `quit()` on shutdown.
- Business logic inside `utils/`; Redis connection code inside `config/`.
- Non-idempotent jobs; huge payloads; no retries/backoff; inline email sending.
- In-memory throttler/cache with multiple instances.
- Cron duplicates on scale-out.
- Webhook signature verified against parsed JSON.
- No timeouts on outbound HTTP.

