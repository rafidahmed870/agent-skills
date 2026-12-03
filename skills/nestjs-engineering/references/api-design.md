# API Design

## Contents
- REST conventions and status codes
- DTOs and validation
- Serialization
- Versioning
- Swagger/OpenAPI
- Pagination, filtering, sorting
- Response format
- Error handling
- Common mistakes

## REST conventions

- Nouns, plural resources: `GET /orders`, `GET /orders/:id`, `POST /orders`, `PATCH /orders/:id`, `DELETE /orders/:id`; actions as sub-resources only when needed (`POST /orders/:id/cancel`).
- Idempotency: GET/PUT/DELETE idempotent; for non-idempotent POSTs that must be retried (payments), accept an `Idempotency-Key` header and store results.
- Status codes: 200 OK, 201 Created (Nest default for POST), 202 Accepted (async job), 204 No Content (`@HttpCode(204)`), 400 validation, 401 unauthenticated, 403 forbidden, 404 not found, 409 conflict, 422 semantic validation (if the project uses it), 429 throttled, 5xx server. Don't return 200 with an error body.
- Follow the project's existing conventions (prefix, casing, envelope).

## DTOs and validation

Default Nest approach: `class-validator` + `class-transformer` with `ValidationPipe` (both packages are required by `ValidationPipe`; install them if absent, e.g. `<pm> add class-validator class-transformer`; `class-validator` does the checks, `class-transformer` turns plain JSON into DTO instances via `@Type`/`@Transform`/`plainToInstance`). Check what the project uses (zod via `nestjs-zod`, valibot) and stay consistent.

```ts
// main.ts or APP_PIPE
app.useGlobalPipes(new ValidationPipe({
  whitelist: true,            // strip unknown props
  forbidNonWhitelisted: true, // reject them
  transform: true,            // instantiate DTOs, coerce primitives
  transformOptions: { enableImplicitConversion: false },
}));
```

```ts
export class CreateUserDto {
  @IsEmail() @Transform(({ value }) => value?.toLowerCase().trim())
  email: string;

  @IsString() @MinLength(12) @MaxLength(128)
  password: string;

  @IsOptional() @IsString() @MaxLength(100)
  name?: string;
}

export class UpdateUserDto extends PartialType(OmitType(CreateUserDto, ['password'])) {}
```

`PartialType/PickType/OmitType/IntersectionType` come from `@nestjs/mapped-types`, or from `@nestjs/swagger` (use the swagger versions when using Swagger so metadata is preserved).

Rules: DTOs are classes (decorators need runtime metadata); separate create/update/query/response DTOs; never accept entities or ORM models directly as input; validate nested objects with `@ValidateNested() @Type(() => Child)`; validate arrays with `{ each: true }`; always validate path/query params (`ParseUUIDPipe`, `ParseIntPipe`, query DTO); set max lengths and array sizes.

## Serialization

Never return raw DB rows containing secrets. Options:
- Response DTO classes + `ClassSerializerInterceptor` with `@Exclude()`/`@Expose()`/`@Transform()` (requires returning class instances: `plainToInstance`).
- Explicit mapping functions (`toResponse(user)`) - simplest and most explicit; preferred with Prisma/Drizzle plain objects.
- Select only required columns in the query.

```ts
@UseInterceptors(ClassSerializerInterceptor)
@Get(':id')
async findOne(@Param('id') id: string) { return new UserResponseDto(await this.users.findOne(id)); }
```

BigInt/Decimal/Date: define their JSON representation explicitly (BigInt isn't JSON-serializable by default).

## Versioning

```ts
app.enableVersioning({ type: VersioningType.URI, defaultVersion: '1' }); // /v1/...
@Controller({ path: 'users', version: '1' })
```
Other types: HEADER, MEDIA_TYPE, CUSTOM. URI is simplest and most cache/debug friendly. Version only on breaking changes; deprecate with `Deprecation`/`Sunset` headers and docs. Global prefix: `app.setGlobalPrefix('api', { exclude: ['health'] })`.

## Swagger / OpenAPI

```ts
const config = new DocumentBuilder().setTitle('API').setVersion('1.0').addBearerAuth().build();
SwaggerModule.setup('docs', app, SwaggerModule.createDocument(app, config));
```
Enable the CLI plugin in `nest-cli.json` (`"plugins": ["@nestjs/swagger"]`) to infer DTO properties and reduce `@ApiProperty` boilerplate. Annotate `@ApiTags`, `@ApiBearerAuth`, `@ApiOperation`, `@ApiOkResponse({ type: X })`, error responses. Restrict or disable docs in production if the API is private.

## Pagination, filtering, sorting

- **Offset** (`page`, `limit`): simple, supports jump-to-page; slower on large offsets and unstable under writes.
- **Cursor/keyset** (`cursor`, `limit`): stable and fast for feeds/large tables; needs deterministic ordering with unique tiebreaker.

```ts
export class PaginationQueryDto {
  @IsOptional() @Type(() => Number) @IsInt() @Min(1) page = 1;
  @IsOptional() @Type(() => Number) @IsInt() @Min(1) @Max(100) limit = 20;
}
export class OrderQueryDto extends PaginationQueryDto {
  @IsOptional() @IsIn(['createdAt', 'total']) sortBy: 'createdAt' | 'total' = 'createdAt';
  @IsOptional() @IsIn(['asc', 'desc']) order: 'asc' | 'desc' = 'desc';
  @IsOptional() @IsEnum(OrderStatus) status?: OrderStatus;
}
```
**Whitelist sortable/filterable fields** - never pass user-provided column names into queries. Always cap `limit`. Return `{ data, meta: { total, page, limit, totalPages } }` (or cursor meta). Add indexes for filter/sort columns (see database-engineering.md).

## Response format

Choose one and apply consistently (or follow the project): bare resource/array (simplest), or an envelope `{ data, meta }`. If using an envelope, implement via a single interceptor and document it; don't wrap in some endpoints only. Keep errors in one shape:

```json
{ "statusCode": 400, "error": "Bad Request", "message": ["email must be an email"], "path": "/users", "timestamp": "...", "requestId": "..." }
```
Or adopt RFC 9457 problem details if the project prefers.

## Error handling

- Throw built-ins (`NotFoundException`, `ConflictException`, `ForbiddenException`...) in services; for domain errors, define typed exceptions (`common/exceptions/` if shared) extending `HttpException` or map via a filter.
- Map ORM errors deliberately (unique violation → 409, FK violation → 409/400, not found → 404) in a filter or in the service; don't leak driver messages.
- Services shouldn't return `null` to signal errors silently; throw or return explicit result types.
- Log 5xx with context; log 4xx at lower level.

## Common mistakes

- Returning entities with password hashes; trusting `@Body()` typed as `any`/interface (no runtime validation).
- Missing `whitelist`; no `limit` cap; sort by arbitrary column.
- Inconsistent envelopes; 200 for errors.
- Breaking changes without versioning.
- Using `@Res()` for simple responses.
- Heavy work in the request path that should be a queue job (return 202).

