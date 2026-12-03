# Security Engineering

Security by design. Review every feature against this checklist; follow existing project security patterns first.

## Contents
- Baseline bootstrap
- Input validation
- Injection (SQL/NoSQL/command)
- XSS
- CSRF
- CORS
- Secure headers
- Rate limiting
- Secrets
- Authentication/authorization boundaries
- Passwords and tokens
- Webhook signatures
- File uploads
- Dependencies and misc
- Checklist

## Baseline bootstrap

```ts
const app = await NestFactory.create(AppModule, { rawBody: true /* only if webhooks need it */ });
app.use(helmet());
app.enableCors({ origin: config.get<string[]>('app.corsOrigins'), credentials: true });
app.useGlobalPipes(new ValidationPipe({ whitelist: true, forbidNonWhitelisted: true, transform: true }));
app.enableShutdownHooks();
app.set('trust proxy', 1); // Express, only when behind exactly one proxy/LB
```
Fastify equivalents: `@fastify/helmet`, `@fastify/cors`, `@fastify/csrf-protection`, `@fastify/rate-limit`. Request body size limits: configure `bodyParser` limits (e.g. 100kb-1mb default for JSON).

## Input validation

Validate everything crossing a trust boundary: body, query, params, headers, uploaded files, webhook payloads, queue payloads from untrusted producers, env vars (at boot). Whitelist-based DTOs, bounds on strings/arrays/numbers, enums for fixed sets. Validation ≠ authorization.

## SQL injection

Use parameterized queries/ORM APIs. Dangerous: string-concatenated SQL, `$queryRawUnsafe`, `sql.raw()`, TypeORM `query()`/QueryBuilder with interpolated strings, dynamic `ORDER BY`/column names from users.
```ts
await prisma.$queryRaw`SELECT * FROM users WHERE email = ${email}`;   // parameterized (tagged template)
// BAD: prisma.$queryRawUnsafe(`... '${email}'`)
// TypeORM: qb.where('u.email = :email', { email })
```
Whitelist dynamic identifiers. Use a least-privilege DB user (no DDL for the app in prod). MongoDB: reject operator objects (`{ $ne: ... }`) in inputs via DTO type checks.

## XSS

APIs returning JSON are mostly safe; risk arises with HTML rendering (templates, emails, markdown, stored user content served as HTML). Escape on output in the template engine, sanitize rich text with an allow-list sanitizer (e.g. `sanitize-html`/DOMPurify) at write or render, set `Content-Type` correctly, apply CSP via helmet for any HTML served, set `X-Content-Type-Options: nosniff`. Don't reflect raw input in error messages rendered as HTML.

## CSRF

Needed when authentication is **automatically attached by the browser** (cookies/sessions). Not needed for pure Bearer-token header auth. For cookie auth: `SameSite=Lax|Strict` + CSRF tokens (double-submit or synchronizer; the old `csurf` is deprecated - use `csrf-csrf` or `@fastify/csrf-protection`) and check `Origin`/`Referer` on state-changing requests. Never change state on GET.

## CORS

Explicit origin allow-list from config; never `origin: '*'` with `credentials: true` (and don't reflect arbitrary origins). Limit methods/headers. CORS is not an authorization mechanism.

## Secure headers

`helmet()` (HSTS, nosniff, frameguard, referrer policy, CSP). Tailor CSP if serving Swagger UI or HTML. Disable `X-Powered-By` (helmet does for Express). TLS terminated at proxy; redirect HTTP→HTTPS there.

## Rate limiting

Global throttling + strict limits on login, signup, password reset, OTP/MFA, expensive endpoints; Redis-backed storage in multi-instance deployments; correct client IP (`trust proxy`). Add account-level lockout/backoff. See infrastructure-utilities.md.

## Secrets management

- Never commit secrets; `.env` in `.gitignore`, commit `.env.example` (no real values).
- Production: secret manager (AWS/GCP Secret Manager, Vault, Doppler, k8s Secrets with encryption) injected as env vars/files.
- Validate required secrets at boot (fail fast); rotate regularly; separate secrets per environment and per purpose (access vs refresh vs webhook).
- Never log secrets/tokens/PII (use pino `redact`); don't return them in errors; don't bake into Docker images or build args.

## Authentication and authorization boundaries

Deny-by-default global guard; per-route opt-out for public. Enforce authorization on the **server** for every resource access (ownership, tenant, role), not just UI. Scope DB queries by tenant/owner to prevent IDOR/BOLA. Separate admin surface and stricter controls. See authentication-authorization.md.

## Passwords and tokens

argon2id/bcrypt; constant-time comparisons for secrets (`crypto.timingSafeEqual`); JWT: pin algorithm, validate `exp/iss/aud`, short TTL, rotate refresh tokens; store tokens hashed; generate randomness with `crypto.randomBytes`/`randomUUID`, never `Math.random`. Encrypt sensitive fields at rest (AES-256-GCM, keys from a KMS) when required.

## Webhook signature verification

```ts
const expected = createHmac('sha256', secret).update(`${timestamp}.${rawBody}`).digest();
const given = Buffer.from(signature, 'hex');
if (given.length !== expected.length || !timingSafeEqual(given, expected)) throw new UnauthorizedException();
if (Math.abs(Date.now() / 1000 - Number(timestamp)) > 300) throw new UnauthorizedException(); // replay window
```
Use the raw bytes (`rawBody: true`), not re-serialized JSON; prefer the provider's official SDK verifier; dedupe event IDs; allow-list provider IPs only as defense in depth.

## Secure file uploads

- Enforce size limits (multer `limits`, `ParseFilePipe` with `MaxFileSizeValidator`), count limits.
- Validate type by **content** (magic bytes, e.g. `file-type`), not just `Content-Type`/extension; allow-list types.
- Generate your own storage key; never use client filename/paths (path traversal); store outside web root or in object storage with private ACL; serve via presigned URLs or a download endpoint with authz and `Content-Disposition: attachment`, `nosniff`.
- Virus scanning (ClamAV) for user-shared files; process images (re-encode) to strip payloads/EXIF; guard against decompression bombs and huge image dimensions.
- Prefer presigned direct-to-bucket uploads with constrained conditions.

## Dependencies and misc

- `npm/pnpm/yarn audit` in CI, Dependabot/Renovate, lockfiles committed, pin Node LTS; minimal Docker images, non-root user.
- Disable Swagger/GraphQL playground/introspection in prod unless intended.
- Generic error messages to clients; detailed logs server-side; no stack traces in responses.
- SSRF: when fetching user-supplied URLs, allow-list hosts, block private/link-local ranges, disable redirects or re-validate.
- Mass assignment: whitelist DTO fields; never spread request bodies into ORM `update`.
- Audit log security-relevant events (login, permission change, data export).
- Pagination caps and query complexity limits (GraphQL depth/cost) against DoS.
- Prototype pollution: avoid deep-merging untrusted objects.

## Checklist

- [ ] Global `ValidationPipe` with whitelist; DTOs for all inputs
- [ ] Deny-by-default auth guard; ownership/tenant checks
- [ ] Helmet, explicit CORS, CSRF if cookies
- [ ] Throttling with shared store; strict on auth endpoints
- [ ] Parameterized queries only; identifiers whitelisted
- [ ] Secrets from env/secret manager, validated, never logged
- [ ] Passwords hashed (argon2id/bcrypt); tokens short-lived and rotated
- [ ] Webhooks verified over raw body + replay window
- [ ] Uploads validated by content, size-limited, private storage
- [ ] Dependency scanning in CI; non-root container

