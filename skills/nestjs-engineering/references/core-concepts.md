# Core Concepts

## Contents
- Modules and encapsulation
- Controllers
- Providers and DI
- Custom providers
- Dynamic modules
- Global modules
- Circular dependencies
- Provider scopes
- Lifecycle hooks
- Common mistakes

## Modules and encapsulation

A module groups providers/controllers into a cohesive unit. Providers are **private** unless listed in `exports`. Importing a module gives access only to its exports.

```ts
@Module({
  imports: [UsersModule],          // use UsersModule's exported providers
  controllers: [AuthController],
  providers: [AuthService],
  exports: [AuthService],          // only what others need
})
export class AuthModule {}
```

Use one module per cohesive feature. Re-export (`exports: [OtherModule]`) sparingly. Never register the same provider in multiple modules - import the owning module instead (duplicate instances, broken state).

## Controllers

Map HTTP (or RPC/WS) to service calls. Keep thin.

```ts
@Controller('users')
export class UsersController {
  constructor(private readonly users: UsersService) {}

  @Get(':id')
  findOne(@Param('id', ParseUUIDPipe) id: string) {
    return this.users.findOne(id);
  }
}
```

Avoid `@Res()` unless needed (it disables Nest's response handling and interceptors unless `passthrough: true`).

## Providers and DI

Any `@Injectable()` class (service, repository, factory, helper). Constructor injection is the default; declare dependencies explicitly with `private readonly`. Prefer constructor injection over property injection (`@Inject()` on properties only for inheritance cases).

Why DI: swap implementations in tests, centralize lifecycle, make dependencies visible.

## Custom providers

```ts
// value
{ provide: 'APP_NAME', useValue: 'api' }
// class (swap implementation)
{ provide: StorageService, useClass: process.env.S3 ? S3StorageService : LocalStorageService }
// factory (async, with injected deps)
{
  provide: REDIS_CLIENT,
  inject: [ConfigService],
  useFactory: (config: ConfigService) => new Redis(config.getOrThrow<string>('redis.host')),
}
// alias
{ provide: 'Logger', useExisting: AppLogger }
```

Use **injection tokens** as `const REDIS_CLIENT = Symbol('REDIS_CLIENT')` (or a string const) in a constants file; consume via `@Inject(REDIS_CLIENT)`. Interfaces vanish at runtime so they can't be tokens - use an abstract class or a token.

Use when: wrapping third-party clients, environment-based implementations, async initialization, test doubles.

## Dynamic modules

For configurable, reusable modules. Convention: `register` (per-importer config), `forRoot` (once, app-wide), `forFeature` (per-feature slice); `*Async` variants take `useFactory`/`inject`/`imports`.

```ts
@Module({})
export class RedisModule {
  static forRootAsync(opts: { inject?: any[]; useFactory: (...a: any[]) => RedisOptions }): DynamicModule {
    return {
      module: RedisModule,
      global: true,
      providers: [
        { provide: REDIS_OPTIONS, inject: opts.inject ?? [], useFactory: opts.useFactory },
        { provide: REDIS_CLIENT, inject: [REDIS_OPTIONS], useFactory: (o: RedisOptions) => new Redis(o) },
        RedisService,
      ],
      exports: [RedisService],
    };
  }
}
```

For new code consider `ConfigurableModuleBuilder` (`@nestjs/common`) to generate `register/registerAsync` boilerplate and the options token. Only build a dynamic module if more than one consumer/config is plausible; otherwise a static module reading `ConfigService` is simpler.

## Global modules

`@Global()` makes exports available everywhere without importing. Reserve for true cross-cutting infra (config, logger, Redis client). Overuse hides dependencies and makes modules harder to test and reason about.

## Circular dependencies

Symptoms: "Nest can't resolve dependencies... circular", `undefined` injected.
Fix order:
1. Redesign: extract shared logic into a third provider/module.
2. Replace direct call with an event (`EventEmitter2`) or queue.
3. Last resort `forwardRef(() => X)` on **both** sides (`@Inject(forwardRef(() => X))` and module imports). Also watch file-level circular imports (barrels) - use direct paths.

## Provider scopes

- `DEFAULT` (singleton) - use almost always.
- `REQUEST`/`TRANSIENT` - only when per-request state is unavoidable; the scope **bubbles up** to all dependents (controllers become request-scoped), costing performance. Alternatives: `nestjs-cls` (AsyncLocalStorage) for request context, or pass values as arguments.

## Lifecycle hooks

Order on startup: `onModuleInit` → `onApplicationBootstrap`; shutdown: `onModuleDestroy` → `beforeApplicationShutdown` → `onApplicationShutdown`.

```ts
@Injectable()
export class RedisService implements OnModuleDestroy {
  constructor(@Inject(REDIS_CLIENT) private readonly client: Redis) {}
  async onModuleDestroy() { await this.client.quit(); }
}
```

Shutdown hooks only fire if `app.enableShutdownHooks()` is called in `main.ts`. Use `onModuleInit` for warm-ups/connection checks; don't do heavy blocking work that delays boot without need. Async factories are awaited before the app accepts requests.

## Common mistakes

- Registering providers in `providers` of several modules instead of exporting.
- Forgetting `exports` or importing the module → "can't resolve dependencies".
- Using `@Res()` casually; request-scoped providers casually.
- `@Global()` everywhere; `forwardRef` as a first reaction.
- Business logic in controllers/constructors; async work in constructors (use hooks/factories).
- Injecting interfaces without tokens.
- Not enabling shutdown hooks when connections need closing.

