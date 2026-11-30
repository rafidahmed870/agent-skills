# Scope Detection Guide

Scope is the domain label that tells readers *where* a change lives. A good scope is specific enough to be meaningful but broad enough to group related changes. This guide teaches you how to detect scopes from file paths, project structure, and change patterns.

---

## Core Principles

1. **Scope describes the logical domain, not the file path.** A file at `src/features/payments/services/stripe.ts` has scope `payments`, not `services` or `stripe`.
2. **Scope is consistent within a session.** If you used `auth` for `src/auth/token.ts`, use `auth` again for `src/auth/session.ts`.
3. **Scope is project-aware.** Monorepos, Django apps, and React projects all structure files differently. Adapt to the project.
4. **When ambiguous, ask the user.** Don't guess if a file clearly spans two domains.

---

## Basic Heuristics: Flat or Shallow Project Structure

For projects with simple structures like:
```
src/
  auth.ts
  payments.ts
  users.ts
  database.ts
```

Use the **filename stem** (before `.ts`) as scope:
- `auth.ts` → scope: `auth`
- `payments.ts` → scope: `payments`
- `database.ts` → scope: `db`

---

## Nested Path Parsing

Most real projects are nested. Use the **first significant directory** after `src/`, `lib/`, `app/`, or the project-specific source root.

### Example 1: Feature-Based Structure
```
src/
  features/
    auth/
      login.ts
      session.ts
    payments/
      stripe.ts
      paypal.ts
```
Scope = **second directory level** after `src/`:
- `src/features/auth/login.ts` → scope: `auth`
- `src/features/payments/stripe.ts` → scope: `payments`

### Example 2: Domain-Driven Structure
```
src/
  domains/
    user-management/
      user.entity.ts
      user.service.ts
    billing/
      invoice.entity.ts
      payment.service.ts
```
Scope = **second directory level**, kebab-case normalized:
- `src/domains/user-management/user.entity.ts` → scope: `user-management`
- `src/domains/billing/payment.service.ts` → scope: `billing`

### Example 3: Type-Based Structure (Services, Controllers, Models)
```
src/
  services/
    authService.ts
    paymentService.ts
  controllers/
    authController.ts
    paymentController.ts
  models/
    User.ts
    Payment.ts
```
Scope = **extracted from filename** (the domain word before "Service", "Controller", "Model"):
- `authService.ts` → scope: `auth`
- `paymentService.ts` → scope: `payments`
- `authController.ts` → scope: `auth` (same as authService)
- `User.ts` model + `authService.ts` → both scope: `auth` (group by domain, not layer)

**Key rule:** When files are organized by layer (service/controller/model), extract the domain from the filename and group changes by domain, not by layer.

---

## Project-Type-Specific Scope Maps

Different ecosystems have different conventions. Adapt your scope detection logic based on the project type.

### Node.js / Express / NestJS
```
src/
  auth/            → scope: auth
  users/           → scope: users
  common/          → scope: common
  config/          → scope: config
  middleware/      → scope: middleware (or parent feature if feature-specific)
  utils/           → scope: utils
  database/        → scope: db
  migrations/      → scope: schema
  routes/          → scope: api
```

### Python / Django
```
project/
  apps/
    authentication/   → scope: auth
    billing/          → scope: billing
  core/               → scope: core
  settings/           → scope: config
  migrations/         → scope: schema
  static/             → scope: assets
  templates/          → scope: ui
```
In Django, each app directory is a scope.

### Python / Flask
```
app/
  auth/            → scope: auth
  models/          → scope determined by model name (User.py → scope: users)
  routes/          → scope determined by route name (auth_routes.py → scope: auth)
  utils/           → scope: utils
  config.py        → scope: config
  migrations/      → scope: schema
```

### React / Next.js
```
src/
  components/
    auth/            → scope: auth
    dashboard/       → scope: dashboard
  pages/
    login.tsx        → scope: auth (or pages/login)
    dashboard.tsx    → scope: dashboard
  hooks/
    useAuth.ts       → scope: auth (domain extracted from name)
  services/
    authService.ts   → scope: auth
  styles/            → scope: style
  public/            → scope: assets
```
React apps often mix feature-based and layer-based. Prefer **feature-based scopes** (extract from component/hook/service name).

### Monorepo (Turborepo, Nx, Lerna, pnpm workspaces)
```
packages/
  auth-service/      → scope: auth-service (package name)
  payment-service/   → scope: payment-service
  shared-ui/         → scope: shared-ui
  common-types/      → scope: common
apps/
  web-app/           → scope: web-app (or just: web)
  mobile-app/        → scope: mobile
```
In monorepos, the **workspace/package name** is the scope. Each package is an independent unit.

### Go Projects
```
cmd/
  api/             → scope: api
internal/
  auth/            → scope: auth
  user/            → scope: user
pkg/
  logger/          → scope: logger
migrations/        → scope: schema
```

---

## Handling Ambiguous or Shared Files

Some files don't fit neatly into one scope. Use these strategies:

### Strategy 1: Shared Utilities or Types
Files like `src/utils/helpers.ts` or `src/types/index.ts` don't belong to any feature. Use these scope labels:
- `utils` for utility functions
- `types` for shared type definitions
- `common` for truly shared code
- `core` for foundational abstractions

**Commit separately** from feature-specific changes. Don't mix `feat(auth)` with `refactor(utils)`.

### Strategy 2: Config Files at Root Level
Root-level config files like `.eslintrc.js`, `tsconfig.json`, `.env.example` usually get scope:
- `config` for app config files
- `build` for build tool config
- `ci` for CI/CD config

```
tsconfig.json         → scope: build
.env.example          → scope: config
.github/workflows/    → scope: ci
```

### Strategy 3: Cross-Cutting Changes
If a change touches multiple domains (e.g., adding a logger to auth, payments, and users), you have three options:
1. **Split into separate commits** per scope (preferred if each scope's change is non-trivial)
2. **Use a broader scope** like `core`, `app`, or omit the scope entirely
3. **Ask the user** which scope they prefer

```
# Option 1: Split
refactor(auth): add request logger to auth endpoints
refactor(payments): add request logger to payment endpoints
refactor(users): add request logger to user endpoints

# Option 2: Broad scope
refactor(api): add request logger to all endpoints
```

---

## Parsing Complex Nested Paths

When a path is deeply nested, follow this priority:

1. **Look for a "features" or "modules" or "domains" ancestor directory.** The directory immediately under it is usually the scope.
   ```
   src/modules/user-management/services/email/verification.ts
   → scope: user-management (from /modules/...)
   ```

2. **If no such ancestor, use the first directory under the source root** (`src`, `lib`, `app`):
   ```
   src/auth/middleware/rbac/permissions.ts
   → scope: auth (from /src/auth/...)
   ```

3. **If the first directory is a layer name** (services, controllers, models, routes), extract the domain from the filename:
   ```
   src/services/auth/tokenService.ts
   → scope: auth (from tokenService)
   ```

4. **If truly ambiguous, default to the top-level directory** and ask the user:
   ```
   src/legacy/helpers/authUtils.ts
   → scope: legacy (top-level after src)
   → but ask user: "Should this be 'legacy' or 'auth'?"
   ```

---

## Scope Naming Conventions

Follow these rules for consistent scope labels:

| Guideline | Example |
|---|---|
| Use lowercase, singular or plural as natural | `auth`, `payments`, `users` |
| Use kebab-case for multi-word scopes | `user-management`, `email-templates` |
| Prefer short labels (1–2 words max) | `auth`, not `authentication-and-authorization` |
| Stay consistent with existing scopes in the repo | If `api` exists, don't introduce `endpoints` |
| Avoid file extensions or layer names as scope | ❌ `ts`, `service`, `controller` |
| Avoid overly specific scopes | ❌ `auth-token-refresh`, use `auth` |

---

## Detecting Scope from Commit History

If the repository already has conventional commits, learn from the existing scopes:

```bash
git log --oneline --all | grep -E '^\w+\(' | sed 's/.*(\(.*\)):.*/\1/' | sort | uniq -c | sort -rn
```

This extracts all scopes used historically. The most common ones are likely the canonical scopes for this project.

**Use these scopes preferentially** when files touch the same areas.

---

## Multi-Scope Session Consistency

Within a single commit session, **reuse the same scope labels** for the same areas. Don't switch between `auth` and `authentication` or `db` and `database` within one session.

After the first commit in a session, store the scopes you used in `last_scopes_used` memory. For subsequent commits in the same session, bias toward those labels.

Example:
- First commit: `feat(auth): add token refresh`
- Second commit in same session touching `src/auth/session.ts` → use `auth` again, not `authentication`

---

## When to Omit Scope Entirely

Omit the scope when:
- The change is repository-wide (e.g., dependency upgrade, global style change)
- The change doesn't belong to any domain (e.g., root-level README update)
- The user explicitly said "no scope grouping"

```
chore: update copyright year in all file headers
docs: add architecture overview to README
build: upgrade Node.js to v20
```

---

## Asking the User for Scope Clarification

When a file path is genuinely ambiguous, **ask the user before guessing**:

```
I'm grouping changes for commit. The file `src/shared/auth/helpers.ts` could
belong to scope 'auth' or 'shared'. Which would you prefer?
```

Present options clearly, default to the most logical one, and remember their choice for the rest of the session.

---

## Edge Case: Single File, Multiple Concerns

If a single file has changes that logically belong to two scopes (rare but possible), split the diff into multiple commits:

```bash
# Commit part of the file's diff
git add -p src/mixedFile.ts   # interactively stage hunks
git commit -m "feat(auth): add token validation"

# Commit the rest
git add src/mixedFile.ts
git commit -m "fix(payments): handle null amount in refund"
```

This is advanced. Only do it if the user confirms or the two concerns are truly unrelated.
