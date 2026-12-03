# Authentication and Authorization

## Contents
- Decision overview
- JWT access + refresh tokens with rotation
- Passport strategies and guards
- Public routes pattern
- RBAC, PBAC, policy-based (CASL)
- MFA
- Sessions
- Security implications and trade-offs
- Common mistakes

If the project already has auth, **extend it**; don't replace it.

## Decision overview

| Need | Recommended |
|---|---|
| SPA/mobile API, stateless | Short-lived JWT access token + rotating refresh token |
| Server-rendered web / need instant revocation | Server-side sessions (Redis store) with secure cookies |
| Third-party login | OAuth2/OIDC via Passport strategy (google, github...) |
| Service-to-service | mTLS / signed JWT with audience, or API keys (hashed) |
| Simple roles | RBAC; fine-grained / resource-level | PBAC or policy-based (CASL) |

Prefer an established identity provider (Auth0, Keycloak, Cognito, Better Auth, etc.) when the requirements are large (SSO, social, MFA, org management); building it in-house is costly and risky. Mention this trade-off.

## JWT access + refresh tokens

- Access token: 5-15 min, contains `sub`, `roles`/minimal claims, `iss`, `aud`. Don't put secrets/PII.
- Refresh token: long-lived (days), opaque random or JWT with `jti`; **stored hashed server-side** (DB/Redis) per device/session; **rotated on each use**; reuse of an old (rotated) token → revoke the whole token family (theft detection).
- Delivery: web → refresh token in `HttpOnly; Secure; SameSite` cookie (access token in memory); mobile → secure storage. Avoid localStorage for refresh tokens.
- Use separate secrets/keys for access and refresh; prefer asymmetric (RS256/EdDSA) when other services verify tokens. Pin algorithms in verification.

```ts
// modules/auth/auth.module.ts
JwtModule.registerAsync({
  inject: [ConfigService],
  useFactory: (c: ConfigService) => ({
    secret: c.getOrThrow<string>('auth.jwtSecret'),
    signOptions: { expiresIn: c.getOrThrow<string>('auth.accessTtl') }, // e.g. '15m'
  }),
})
```

```ts
// auth.service.ts (sketch)
async login(dto: LoginDto) {
  const user = await this.users.findByEmail(dto.email);
  // always run a hash compare to limit user-enumeration timing differences
  const ok = await argon2.verify(user?.passwordHash ?? this.dummyHash, dto.password);
  if (!user || !ok) throw new UnauthorizedException('Invalid credentials');
  return this.issueTokens(user);
}

async refresh(userId: string, presented: string, sessionId: string) {
  const session = await this.sessions.find(sessionId, userId);
  if (!session || !(await argon2.verify(session.tokenHash, presented))) {
    await this.sessions.revokeFamily(userId, sessionId);        // reuse detected
    throw new UnauthorizedException();
  }
  return this.issueTokens(user, sessionId);                      // rotates: store new hash
}
```
Logout = delete the session/refresh record; "logout all" = delete all for the user. For access-token revocation before expiry use a short TTL, plus a Redis denylist keyed by `jti` only if truly required.

## Passport strategies and guards

```ts
@Injectable()
export class JwtStrategy extends PassportStrategy(Strategy) {
  constructor(config: ConfigService, private users: UsersService) {
    super({
      jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),
      ignoreExpiration: false,
      secretOrKey: config.getOrThrow<string>('auth.jwtSecret'),
      algorithms: ['HS256'],
    });
  }
  async validate(payload: JwtPayload) { return { id: payload.sub, roles: payload.roles }; } // becomes req.user
}

@Injectable()
export class JwtAuthGuard extends AuthGuard('jwt') {
  constructor(private reflector: Reflector) { super(); }
  canActivate(ctx: ExecutionContext) {
    if (this.reflector.getAllAndOverride<boolean>(IS_PUBLIC, [ctx.getHandler(), ctx.getClass()])) return true;
    return super.canActivate(ctx);
  }
}
```
Use `@nestjs/passport` + `passport-jwt` (or `passport-local`, OAuth strategies). Strategy-specific guards live in `modules/auth/guards/`; a globally-registered auth guard may be placed in `common/guards/` or `modules/auth/guards/` - follow the project.

## Secure by default (public routes)

Register `JwtAuthGuard` globally via `APP_GUARD` and opt out with `@Public()` (`SetMetadata(IS_PUBLIC, true)`). Deny-by-default prevents accidentally unprotected endpoints.

## RBAC

```ts
export const Roles = Reflector.createDecorator<Role[]>();
@Roles([Role.Admin]) @Delete(':id') remove() {}
```
Guard reads `req.user.roles` (see request-lifecycle.md). Simple and fast; roles coarse. Source roles from the DB (or token if short-lived) - tokens can go stale after role changes.

## PBAC / policy-based

- **PBAC**: users/roles map to permissions (`orders:read`, `orders:refund`); guard checks `@RequirePermissions('orders:refund')`. Store role→permission in DB; cache in Redis with invalidation.
- **Policy-based / ABAC**: decide on user + resource + context (owner, tenant, status). CASL (`@casl/ability`) is the common choice; or a `PoliciesGuard` with handler classes.

```ts
// resource-level check belongs in the service/policy, not only the guard
const order = await this.orders.findOne(id);
if (order.userId !== user.id && !user.can('orders:read:any')) throw new ForbiddenException();
```
Guards can't easily know the resource before it's loaded: do ownership/tenant checks in the service or a policy class, and **always filter queries by tenant/owner** to prevent IDOR/BOLA.

## MFA

- TOTP (RFC 6238) via `otplib`/`speakeasy`-style libs: enrollment returns secret + `otpauth://` URI (QR), verify first code before enabling; store secret **encrypted at rest**; generate hashed single-use recovery codes.
- Login flow: password OK → issue a **short-lived "mfa_pending" token with limited scope** → verify code → issue real tokens. Rate-limit code attempts; prevent code replay within the window.
- Also consider WebAuthn/passkeys (`@simplewebauthn/server`), SMS/email OTP as weaker fallbacks (SIM-swap, phishing).

## Sessions

Cookie sessions (`express-session` + `connect-redis`, or `@fastify/session`): set `httpOnly`, `secure`, `sameSite`, rolling expiry, regenerate ID on login, destroy on logout. Needs CSRF protection (see security.md). Pick sessions when you need instant revocation, simple web apps; JWT when many independent clients/services.

## Passwords

Hash with **argon2id** (`argon2`) or bcrypt (cost ≥ 12; `bcrypt`/`bcryptjs`). Never SHA/MD5; never log passwords/tokens. Enforce length (≥ 12) over complexity rules; check breached passwords if feasible. Rate-limit and add lockout/backoff on login, reset, and MFA endpoints (`@nestjs/throttler` with tight limits). Password reset: single-use, hashed, short-TTL token; uniform responses to avoid account enumeration.

## Trade-offs

| Choice | Pros | Cons |
|---|---|---|
| Stateless JWT | Scales, no lookups | Hard to revoke; claims go stale |
| Refresh rotation + DB | Revocable, theft detection | State + storage, race handling on parallel refreshes (grace window) |
| Sessions | Easy revoke, small cookie | State store, CSRF, sticky/central store |
| Roles in token | No DB hit | Stale after change |
| External IdP | Less risk/effort | Cost, lock-in |

## Common mistakes

- Long-lived access tokens; storing refresh tokens in plaintext or localStorage.
- Not pinning JWT algorithm; weak/shared/default secrets; `ignoreExpiration: true`.
- Authorization only at route level, no ownership checks (IDOR).
- Trusting client-sent role/tenant fields.
- Distinct error messages for "user not found" vs "bad password".
- Guards ordered wrongly (roles before authentication).
- No rate limiting on auth endpoints.

