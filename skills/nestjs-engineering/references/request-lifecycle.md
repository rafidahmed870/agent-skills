# Request Lifecycle

## Contents
- Execution order
- Responsibilities and selection guide
- Binding levels
- Examples
- Gotchas

## Execution order

Incoming request:
1. **Middleware** - global, then module-bound
2. **Guards** - global → controller → route
3. **Interceptors (pre)** - global → controller → route
4. **Pipes** - global → controller → route → route-param
5. **Controller handler** (and services)
6. **Interceptors (post)** - reverse order (route → controller → global)
7. **Exception filters** - route → controller → global (first matching handles errors thrown anywhere above, including guards/pipes/interceptors)
8. Response

## Selection guide

| Need | Use | Why |
|---|---|---|
| Raw request tweaks, request IDs, body parsers, CORS-like low-level concerns | Middleware | Runs before routing context (no `ExecutionContext`/handler metadata) |
| "Is this caller allowed?" (authn/authz, roles, API keys) | Guard | Has `ExecutionContext` + `Reflector` metadata; returns boolean/throws |
| Validate/transform input | Pipe | Runs per-argument, typed with metatype |
| Logging timing, response mapping, caching, timeouts, retries, serialization wrapping | Interceptor | Wraps handler with RxJS before and after |
| Convert errors to consistent responses | Exception filter | Central error shape |
| Attach metadata to handlers | `SetMetadata`/`Reflector.createDecorator` | Read in guards/interceptors |

Don't authenticate in middleware if a guard can do it; don't validate in guards; don't shape success responses in filters.

## Binding levels

- Global: `app.useGlobalPipes(...)` (no DI) vs preferred **`APP_GUARD`/`APP_PIPE`/`APP_INTERCEPTOR`/`APP_FILTER` providers** in a module (DI-enabled).
- Controller/route: `@UseGuards()`, `@UseInterceptors()`, `@UsePipes()`, `@UseFilters()`.
- Param: `@Param('id', ParseUUIDPipe)`.

```ts
@Module({
  providers: [
    { provide: APP_GUARD, useClass: JwtAuthGuard },
    { provide: APP_GUARD, useClass: RolesGuard },        // order = registration order
    { provide: APP_PIPE, useValue: new ValidationPipe({ whitelist: true, transform: true }) },
    { provide: APP_INTERCEPTOR, useClass: LoggingInterceptor },
    { provide: APP_FILTER, useClass: AllExceptionsFilter },
  ],
})
export class AppModule {}
```

## Examples

**Middleware (functional)**
```ts
export function requestId(req: Request, _res: Response, next: NextFunction) {
  req.headers['x-request-id'] ??= randomUUID();
  next();
}
// consumer.apply(requestId).forRoutes('*')  // Nest 11 / Express 5: use '{*splat}' or forRoutes({ path: '*splat', method: RequestMethod.ALL })
```

**Guard with metadata**
```ts
export const Roles = Reflector.createDecorator<Role[]>();

@Injectable()
export class RolesGuard implements CanActivate {
  constructor(private reflector: Reflector) {}
  canActivate(ctx: ExecutionContext): boolean {
    const roles = this.reflector.getAllAndOverride(Roles, [ctx.getHandler(), ctx.getClass()]);
    if (!roles) return true;
    const { user } = ctx.switchToHttp().getRequest();
    return roles.some((r) => user?.roles?.includes(r));
  }
}
```

**Interceptor**
```ts
@Injectable()
export class TimingInterceptor implements NestInterceptor {
  intercept(ctx: ExecutionContext, next: CallHandler) {
    const start = Date.now();
    return next.handle().pipe(tap(() => Logger.log(`${Date.now() - start}ms`, 'HTTP')));
  }
}
```

**Filter**
```ts
@Catch()
export class AllExceptionsFilter implements ExceptionFilter {
  constructor(private readonly adapterHost: HttpAdapterHost) {}
  catch(exception: unknown, host: ArgumentsHost) {
    const { httpAdapter } = this.adapterHost;
    const ctx = host.switchToHttp();
    const status = exception instanceof HttpException ? exception.getStatus() : 500;
    const body = exception instanceof HttpException ? exception.getResponse() : { message: 'Internal server error' };
    httpAdapter.reply(ctx.getResponse(), typeof body === 'string' ? { statusCode: status, message: body } : body, status);
  }
}
```
Log the full error server-side; never leak stack traces or DB errors to clients.

## Gotchas

- Guards run **after** middleware, so `req.user` set by a Passport guard is not available in middleware.
- Exceptions thrown in guards are handled by filters, but the interceptors' post phase won't run for them.
- Global pipes registered via `useGlobalPipes` can't inject dependencies; use `APP_PIPE`.
- Multiple global guards run in registration order - put authentication before authorization.
- Path syntax for middleware/`forRoutes` wildcards changed in Nest 11 (Express 5 / path-to-regexp v8): use named wildcards like `*splat`. Check the project's version.
- Fastify vs Express differ in `req/res` types; don't touch the raw objects unless needed.
- Microservices/WS/GraphQL contexts: use `ctx.getType()` and `switchToRpc()/switchToWs()` or `GqlExecutionContext` in shared guards.

