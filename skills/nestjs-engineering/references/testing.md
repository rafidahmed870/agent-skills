# Testing

Use the project's existing runner (Nest default: Jest + ts-jest; many projects use Vitest/SWC) and scripts (`test`, `test:e2e`, `test:cov`). Detect the package manager before running anything.

## Contents
- Strategy
- Unit tests and provider mocking
- Controller tests
- Guard tests
- Interceptor tests
- Pipe/filter tests
- Integration tests and database testing
- E2E tests
- Fixtures and factories
- Queue/Redis/external services
- Common mistakes

## Strategy

| Level | Scope | Speed | What for |
|---|---|---|---|
| Unit | one provider, deps mocked | fast | business rules, branching, error mapping |
| Integration | module + real DB/Redis | medium | queries, transactions, migrations, repositories |
| E2E | full app over HTTP (supertest) | slower | wiring, guards/pipes/filters, auth flows, contracts |

Test behavior and contracts, not implementation details. Prefer fewer, meaningful tests: unit for logic, a thin e2e layer for critical flows. Co-locate unit tests as `*.spec.ts`; e2e in `test/`.

## Unit tests and provider mocking

```ts
describe('UsersService', () => {
  let service: UsersService;
  let prisma: DeepMockProxy<PrismaService>;   // jest-mock-extended, or hand-written mock

  beforeEach(async () => {
    const module = await Test.createTestingModule({
      providers: [UsersService, { provide: PrismaService, useValue: mockDeep<PrismaService>() }],
    }).compile();
    service = module.get(UsersService);
    prisma = module.get(PrismaService);
  });

  it('throws NotFound when user missing', async () => {
    prisma.user.findUnique.mockResolvedValue(null);
    await expect(service.findOne('x')).rejects.toBeInstanceOf(NotFoundException);
  });
});
```
- Override providers: `.overrideProvider(MailerService).useValue(fake)`; guards: `.overrideGuard(JwtAuthGuard).useValue({ canActivate: () => true })`.
- Tokens: `{ provide: REDIS_CLIENT, useValue: fakeRedis }`.
- Request-scoped/transient providers: `module.resolve(Class)`; use `jest.useFakeTimers()` for time logic; inject `ConfigService` via `ConfigModule.forRoot({ load: [...], isGlobal: true })` or a stub.
- Auto-mock unknown deps: `.useMocker(createMock)` (`@golevelup/ts-jest`).

## Controller tests

Controllers are thin; usually covered by e2e. Unit-test only when they have logic: instantiate with mocked service; assert delegation and params. Don't test the framework (routing/decorators) in unit tests.

## Guard tests

```ts
const ctx = (user?: any, handlerRoles?: Role[]) => createMock<ExecutionContext>({
  switchToHttp: () => ({ getRequest: () => ({ user }) }),
  getHandler: () => handler, getClass: () => Cls,
});
it('denies when role missing', () => {
  reflector.getAllAndOverride = jest.fn().mockReturnValue([Role.Admin]);
  expect(guard.canActivate(ctx({ roles: [Role.User] }))).toBe(false);
});
```
Also e2e: 401 without token, 403 with wrong role, 200 with right role, public route accessible.

## Interceptor tests

```ts
const next: CallHandler = { handle: () => of({ id: 1 }) };
const result = await lastValueFrom(interceptor.intercept(execCtx, next));
expect(result).toEqual({ data: { id: 1 } });
```
Test error paths with `throwError(() => new Error())`, and timing/caching via fake timers.

## Pipe and filter tests

Pipes: `await pipe.transform(value, { type: 'body', metatype: Dto })`; DTO validation: `plainToInstance` + `validate`. Filters: pass a mocked `ArgumentsHost`, assert status/body and that internals aren't leaked.

## Integration tests and database testing

- Use a **real PostgreSQL** (Testcontainers or docker-compose) matching production; avoid SQLite substitutes.
- Apply real migrations to the test DB once (global setup); isolate tests via transaction rollback, `TRUNCATE ... RESTART IDENTITY CASCADE` between tests, or a schema/DB per worker (parallel runs).
- Test: unique/FK constraints, transaction rollback behavior, pagination/sort queries, N+1 regressions.
- Keep DB tests deterministic: fixed clocks/ids where relevant, explicit ordering.

## E2E tests

```ts
let app: INestApplication;
beforeAll(async () => {
  const mod = await Test.createTestingModule({ imports: [AppModule] })
    .overrideProvider(MailerService).useValue(fakeMailer)
    .compile();
  app = mod.createNestApplication();
  configureApp(app);           // SAME pipes/filters/prefix/versioning as main.ts - extract a shared setup function
  await app.init();
});
afterAll(async () => { await app.close(); });

it('POST /users validates', () =>
  request(app.getHttpServer()).post('/users').send({ email: 'bad' }).expect(400));
```
Pitfall: global pipes/filters set via `app.useGlobal*` in `main.ts` aren't applied in tests unless you reuse the same setup function (or register via `APP_*` providers). Close the app, Redis, and DB handles to avoid open-handle hangs (`--detectOpenHandles`). Authenticate with real login flow or a helper that signs a test JWT with the test secret.

## Fixtures and factories

Factory functions with overridable defaults (`@faker-js/faker` seeded for reproducibility), persisting via the real service/ORM in integration tests:
```ts
export const buildUser = (o: Partial<User> = {}): User => ({ id: randomUUID(), email: faker.internet.email(), role: Role.User, ...o });
export const createUser = (db: Db, o?: Partial<User>) => db.user.create({ data: buildUser(o) });
```
Keep factories in `test/factories/` (or follow project). Avoid shared mutable fixtures and test-order dependence.

## Queue, Redis, external services

- Unit: mock the `Queue` (`getQueueToken(NAME)` provider) and assert `add` args; test processor `process()` directly with a fake job.
- Integration: real Redis container for BullMQ behavior (retries, delays).
- External HTTP: `nock`/`msw`/mocked client; never call live third parties in CI; test timeouts/retries/error mapping.

## Common mistakes

- Mocking everything so tests pass but verify nothing; asserting on private calls.
- E2E app not configured like production (missing pipes/filters/versioning).
- Shared DB state between tests; relying on execution order.
- Not closing app/connections → hanging runs.
- Snapshot-testing large responses blindly.
- Chasing 100% coverage over meaningful coverage; flaky time/random dependent tests.
- Running tests with a different package manager than the project's.

