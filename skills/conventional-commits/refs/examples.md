# Conventional Commits — Real-World Examples

This file is a living reference of commit message patterns across different project types and situations. When you're unsure how to phrase something, find the closest example here and adapt it.

---

## Anatomy of a Perfect Commit

```
feat(payments): add support for partial refunds

Previously, refunds had to be for the full original amount. This change
adds a `refund_amount` field to the POST /refunds endpoint, allowing
merchants to issue refunds for any amount up to the original charge.

Closes #482
```

Breaking it down:
- **`feat`** — new capability for consumers
- **`(payments)`** — the logical domain this touches
- **`add support for partial refunds`** — imperative, lowercase, under 72 chars, says what and implies why
- **Body** — explains the before/after, gives context a diff can't provide
- **Footer** — links to the issue that requested this feature

---

## Feature Commits

```
feat(auth): add Google OAuth2 login option
```
```
feat(dashboard): introduce real-time visitor count widget
```
```
feat(api): expose bulk user import via CSV upload endpoint
```
```
feat(search): add fuzzy matching for product name queries
```
```
feat(notifications): allow users to configure email frequency preferences
```
```
feat(cli): add --dry-run flag to migration command
```

**With body — when the change needs context:**
```
feat(subscriptions): allow downgrading plan mid-billing cycle

Previously, downgrades were only processed at the end of the billing
period. This change applies downgrades immediately with prorated credit
applied to the next invoice. Merchants requested this in feedback
sessions to reduce churn from frustrated users.

Closes #301
```

---

## Bug Fix Commits

```
fix(auth): prevent infinite redirect loop on expired session
```
```
fix(cart): recalculate totals when coupon code is removed
```
```
fix(api): return 422 instead of 500 for malformed request body
```
```
fix(ui): stop modal from reopening after user dismisses it
```
```
fix(email): encode special characters in recipient display name
```
```
fix(payments): handle Stripe webhook retry without duplicating charges
```

**With body — when the bug needs explanation:**
```
fix(cache): invalidate user permissions cache on role change

The permissions cache was being keyed only on user ID, so when an
admin changed a user's role the cache would serve stale data until
TTL expiry (up to 15 minutes). Now the cache key includes a role
version hash that changes on any permission update.

Fixes #719
```

---

## Breaking Change Commits

```
feat!(api): remove deprecated /v1/users endpoint

BREAKING CHANGE: The /v1/users endpoint has been removed. All clients
must migrate to /v2/users before upgrading. See migration guide at
docs/migrations/v1-to-v2.md.
```

```
fix!(auth): change token format from JWT to opaque string

BREAKING CHANGE: Access tokens are no longer JWTs. Clients that were
decoding the token payload locally must stop doing so. Use the
GET /me endpoint to retrieve user information instead.
```

```
refactor!(config): rename DATABASE_URL to DB_CONNECTION_STRING

BREAKING CHANGE: The environment variable DATABASE_URL is no longer
read. Update your .env files and deployment configs to use
DB_CONNECTION_STRING before deploying this version.
```

---

## Refactor Commits

```
refactor(auth): extract token signing into dedicated TokenService class
```
```
refactor(api): consolidate error response format across all handlers
```
```
refactor(db): replace raw SQL strings with parameterized query builder
```
```
refactor(ui): break apart 800-line ProductPage into focused subcomponents
```
```
refactor: move shared type definitions to src/types/index.ts
```

---

## Performance Commits

```
perf(search): add composite index on (category_id, created_at) columns
```
```
perf(images): switch to WebP format for product thumbnails
```
```
perf(api): cache user permissions lookup with 5-minute TTL
```
```
perf(ui): virtualize long order history list to reduce DOM nodes
```

**With body:**
```
perf(reports): precompute monthly aggregates in background job

Report generation was running full table scans on 2M+ rows on each
page load, causing 8–12 second load times. Aggregates are now computed
nightly and stored in report_cache. Load times dropped to under 200ms.
```

---

## Documentation Commits

```
docs(readme): add quickstart guide for local development setup
```
```
docs(api): document all error codes returned by /auth endpoints
```
```
docs(contributing): explain branch naming and PR process
```
```
docs(payments): add sequence diagram for webhook retry logic
```
```
docs: fix broken link to deployment guide in CONTRIBUTING.md
```

---

## Style / Formatting Commits

```
style: apply prettier formatting to all TypeScript source files
```
```
style(api): normalize import ordering per ESLint rule
```
```
style(components): convert template literals to string concatenation per style guide
```

---

## Test Commits

```
test(auth): add unit tests for token expiry edge cases
```
```
test(api): add integration tests for rate limiting middleware
```
```
test(payments): mock Stripe client in webhook handler tests
```
```
test: increase coverage for user validation utilities to 90%
```
```
test(ui): fix flaky snapshot tests in CartSummary component
```

---

## Schema / Migration Commits

```
schema(users): add last_login_at timestamp column
```
```
schema(products): add soft-delete support via deleted_at column
```
```
schema(orders): rename status to fulfillment_status for clarity
```
```
schema(sessions): drop legacy cookie_token column
```

**With body — when migration impact needs explanation:**
```
schema(users): add multi-tenancy support via organization_id column

Adds organization_id (UUID, NOT NULL) to the users table with a
foreign key to the new organizations table. Existing users are
migrated to a default organization created during the migration.
Run: rails db:migrate (or equivalent) before deploying this version.
```

---

## Build / Dependency Commits

```
build(deps): upgrade Next.js from 13.4 to 14.0
```
```
build: add path aliases to tsconfig to remove ../../ import chains
```
```
build(webpack): enable module federation for micro-frontend setup
```
```
build(deps): remove unused axios dependency, use native fetch
```

---

## CI / CD Commits

```
ci: add automated deployment to staging on merge to develop
```
```
ci: cache pip dependencies between workflow runs
```
```
ci(docker): reduce image size by switching to alpine base
```
```
ci: add CodeQL security scanning to PR checks
```

---

## Chore Commits

```
chore: add node_modules and .env to .gitignore
```
```
chore(deps): remove three unused npm packages
```
```
chore: update copyright year in license header
```
```
chore(scripts): add db:seed shorthand to package.json scripts
```

---

## Revert Commits

```
revert: feat(notifications): add push notification support

This reverts commit 8f3a1bc. The push notification service is
causing memory leaks in production under load. Reverting until
the underlying SDK issue is resolved upstream.
```

---

## Multi-Scope Session Example

Here's what a full session looks like when files span multiple domains:

**Changed files:**
```
src/auth/token.ts          → modified
src/auth/session.ts        → modified
src/api/users.ts           → modified
src/db/migrations/004.sql  → new
README.md                  → modified
```

**Resulting commits:**

```
feat(auth): add silent token refresh on API calls
fix(api): return proper 404 when user record is not found
schema(users): add refresh_token_hash column for token rotation
docs(readme): update authentication flow diagram
```

Each commit is atomic, independently understandable, and correctly typed.

---

## Anti-Patterns to Avoid

**Don't describe files, describe changes:**
```
# Bad
fix: update user.ts and api.ts

# Good
fix(api): prevent double-submission of payment form
```

**Don't use past tense:**
```
# Bad
feat(auth): added Google login

# Good
feat(auth): add Google login
```

**Don't combine unrelated changes:**
```
# Bad
feat(auth): add OAuth and also fix the cart bug and update README

# Good — split into three commits:
feat(auth): add OAuth2 login
fix(cart): recalculate totals on item removal
docs(readme): add OAuth configuration section
```

**Don't be vague:**
```
# Bad
fix: bug fix
chore: updates
feat: new stuff

# Good
fix(payments): handle null amount in refund response
chore: remove console.log statements from production code
feat(search): add filter by price range to product search
```

---

## React / Next.js Project Examples

React projects mix component names, hook names, page routes, and service files. Scope comes from the feature domain, not the layer (component vs. hook vs. service).

**Changed files:**
```
src/components/auth/LoginForm.tsx          → modified
src/components/auth/LoginForm.test.tsx     → modified
src/hooks/useAuth.ts                       → modified
src/services/authService.ts               → modified
src/pages/login.tsx                        → modified
src/styles/auth.module.css                → modified
```

**Resulting commits (grouped by scope):**
```
feat(auth): add "remember me" checkbox to login form

The login form now accepts a rememberMe boolean that extends the session
token TTL from 1 hour to 30 days. The preference is stored in localStorage
so it persists across browser restarts.

Closes #204
```
```
style(auth): apply CSS module class naming convention to login styles
```
```
test(auth): add test for session persistence with rememberMe enabled
```

---

**Single-component refactor:**
```
refactor(dashboard): extract StatsCard into reusable component

The dashboard had three inline implementations of a stats card pattern,
each with slightly different markup. StatsCard is now a shared component
in src/components/common/ accepting title, value, delta, and trend props.
```

**Next.js App Router page addition:**
```
feat(settings): add notification preferences page at /settings/notifications
```
```
feat(api): add GET /api/settings/notifications and PATCH handler
```

**React Query / data fetching:**
```
perf(products): add staleTime of 5 minutes to product list query

Product data changes infrequently. Reducing refetch frequency on window
focus eliminates ~80% of redundant network requests on the product listing
page without meaningfully increasing staleness risk.
```

**Component library / design system:**
```
feat(ui): add size variants (sm, md, lg) to Button component
fix(ui): prevent Button from submitting parent form when type is not set
docs(ui): add Storybook stories for all Button variants
```

---

## Python / Django Project Examples

Django organizes code into apps. Each app is its own scope. Migrations always belong to `schema`, not the app name.

**Changed files:**
```
authentication/models.py           → modified
authentication/views.py            → modified
authentication/urls.py             → modified
authentication/serializers.py      → modified (DRF)
authentication/tests/test_views.py → modified
billing/models.py                  → modified
migrations/0014_add_refresh_token.py → new
requirements.txt                   → modified
```

**Resulting commits:**
```
build(deps): add djangorestframework-simplejwt for token authentication
```
```
schema(auth): add refresh_token and token_expiry fields to UserProfile
```
```
feat(auth): implement JWT refresh token endpoint using simplejwt
```
```
feat(billing): associate active subscription to UserProfile on login
```
```
test(auth): add tests for token refresh expiry and rotation behavior
```

---

**Django signals:**
```
feat(notifications): send welcome email via post_save signal on User creation

Previously, welcome emails were triggered manually in the registration
view. Moving to a post_save signal ensures the email fires regardless of
how a user is created (admin panel, management command, or API).
```

**Django management command:**
```
feat(billing): add management command to backfill missing invoice records

Usage: python manage.py backfill_invoices --from 2024-01-01 --dry-run
The --dry-run flag prints affected records without writing to the database.
```

**Django REST Framework serializer change:**
```
fix(api): exclude soft-deleted records from UserSerializer queryset

The serializer was returning deleted users in nested relationship fields.
Added a custom get_queryset method filtered by is_deleted=False.

Fixes #387
```

**Celery task:**
```
feat(email): add async task for sending bulk promotional emails via Celery

Sending bulk emails synchronously was blocking request threads for up to
30 seconds. The send_promotional_email task now runs in the background
worker pool, with per-recipient error handling and retry on SMTP failure.
```

**Django migration with data migration:**
```
schema(users): split full_name into first_name and last_name columns

Adds first_name and last_name columns, then backfills them by splitting
the existing full_name on the first space. The full_name column is kept
for one release cycle and will be dropped in a follow-up migration.

Run: python manage.py migrate before deploying.
```

---

## Monorepo Examples (Turborepo / pnpm workspaces / Nx)

In monorepos, each workspace package is its own scope. The package name is the scope, not a feature within it.

**Repository structure:**
```
packages/
  auth-service/        → scope: auth-service
  payment-service/     → scope: payment-service
  shared-types/        → scope: shared-types
  email-templates/     → scope: email-templates
apps/
  web/                 → scope: web
  admin/               → scope: admin
  mobile/              → scope: mobile
```

---

**Cross-package feature addition:**
```
feat(shared-types): add RefreshTokenPayload and TokenRotationOptions types
```
```
feat(auth-service): implement token rotation using RefreshTokenPayload type
```
```
feat(web): handle token rotation in axios interceptor
```

Each package gets its own commit, in dependency order: shared types first, then the service that uses them, then the app that calls the service.

---

**Shared package breaking change:**
```
feat!(shared-types): rename UserRole enum values to SCREAMING_SNAKE_CASE

BREAKING CHANGE: UserRole.admin is now UserRole.ADMIN, UserRole.user is
now UserRole.USER. Update all packages that import UserRole before
upgrading. Affected packages: auth-service, web, admin.
```
```
fix(auth-service): update UserRole references to SCREAMING_SNAKE_CASE
```
```
fix(web): update UserRole references to SCREAMING_SNAKE_CASE
```
```
fix(admin): update UserRole references to SCREAMING_SNAKE_CASE
```

---

**Monorepo infrastructure change:**
```
build(turbo): add remote caching configuration for CI builds

Turborepo remote cache is now configured via TURBO_TOKEN and TURBO_TEAM
environment variables. CI pipeline build times dropped from ~8 minutes
to ~90 seconds for unchanged packages.
```

**Package-level dependency upgrade:**
```
build(payment-service): upgrade stripe SDK from v12 to v14

v14 introduces native TypeScript types. Removed the @types/stripe
dev dependency. No behavior changes — existing tests pass unchanged.
```

**Root-level monorepo tooling:**
```
chore: add syncpack to enforce consistent dependency versions across packages
ci: run syncpack check in PR pipeline to catch version drift
```

**New package scaffolding:**
```
feat(notification-service): scaffold new notification microservice package

Adds the notification-service workspace with Express, TypeScript config,
and basic health check endpoint. No business logic yet — this sets up the
package for the work in #512.
```

---

## Go Project Examples

Go projects use packages as the natural unit of scope. Use the package name or the `cmd/` target.

**Changed files:**
```
internal/auth/token.go       → modified
internal/auth/token_test.go  → modified
internal/user/repository.go  → modified
cmd/api/main.go              → modified
migrations/005_sessions.sql  → new
```

**Resulting commits:**
```
schema(sessions): add sessions table for persistent token storage
```
```
feat(auth): store issued tokens in sessions table for revocation support
```
```
fix(user): return sql.ErrNoRows as 404 instead of 500 in GetByID
```
```
test(auth): add table-driven tests for token expiry boundary conditions
```

---

**Go interface change (breaking):**
```
feat!(auth): add Context parameter to all Authenticator interface methods

BREAKING CHANGE: The Authenticator interface now requires a context.Context
as the first argument on Authenticate(), Revoke(), and Refresh(). Update
all implementations and call sites. The change enables proper timeout
propagation from HTTP handlers to downstream token operations.
```

**Go module dependency:**
```
build(deps): upgrade golang.org/x/crypto to v0.17.0 for CVE-2023-48795

Upgrades the SSH implementation to patch the Terrapin attack vulnerability.
No API changes required — the fix is internal to the crypto package.
```

---

## Full End-to-End Session: Payment Feature

A complete session showing diff analysis → scope detection → ordering → commits for a real feature across multiple files and project layers.

**Task:** Add Stripe payment integration to a Node.js/Express + React app.

**Changed files after the work:**
```
package.json                              → stripe SDK added
src/db/migrations/010_payments_table.sql  → new
src/models/Payment.ts                     → new
src/services/paymentService.ts            → new
src/routes/payments.ts                    → new
src/middleware/stripeWebhook.ts           → new
src/types/payments.ts                     → new (shared types)
src/components/checkout/CheckoutForm.tsx  → new (React)
src/components/checkout/PaymentStatus.tsx → new (React)
src/hooks/useCheckout.ts                  → new (React hook)
tests/services/paymentService.test.ts     → new
tests/routes/payments.test.ts             → new
docs/api/payments.md                      → new
.env.example                              → modified (new STRIPE_* keys added)
```

**Dependency analysis:**
```
package.json (stripe) ───────────────► paymentService.ts, stripeWebhook.ts
payments_table.sql ──────────────────► Payment.ts model
payments.ts (types) ─────────────────► paymentService.ts, components
Payment.ts ──────────────────────────► paymentService.ts
paymentService.ts ───────────────────► routes/payments.ts, stripeWebhook.ts
routes/payments.ts ──────────────────► tests/routes
components/ + hooks/ ────────────────► (independent, parallel to backend)
tests/ ───────────────────────────────► validates service and routes
docs/ ────────────────────────────────► documents final API
.env.example ────────────────────────► (documentation, last)
```

**Commits in dependency order:**
```
1. build(deps): add stripe SDK v14 for payment processing
```
```
2. schema(payments): add payments table with status, amount, and stripe_id columns
```
```
3. feat(payments): add Payment model and shared payment type definitions
```
```
4. feat(payments): implement PaymentService with charge, refund, and webhook handling

Wraps the Stripe SDK with application-level error handling, idempotency
key generation, and audit logging. Each method maps Stripe errors to
typed application errors that the route layer can handle consistently.
```
```
5. feat(api): add POST /payments/charge and POST /payments/refund endpoints
```
```
6. feat(api): add Stripe webhook handler with signature verification
```
```
7. feat(checkout): add CheckoutForm and PaymentStatus components
```
```
8. feat(checkout): add useCheckout hook for payment state management
```
```
9. test(payments): add unit and integration tests for PaymentService
```
```
10. test(api): add tests for charge, refund, and webhook endpoints
```
```
11. docs(api): document payment endpoints and webhook event types
```
```
12. chore: add STRIPE_SECRET_KEY and STRIPE_WEBHOOK_SECRET to .env.example
```
