# Commit Types Reference

This file is the authoritative guide for choosing a commit type. Every commit you create must begin with one of these types. Picking the right one isn't just about convention — it's about communicating intent clearly to anyone who reads the history later.

---

## The Golden Rule of Type Selection

Ask yourself: **"What is the primary effect of this change on the person using this software?"**

- Does it give them something new they couldn't do before? → `feat`
- Does it fix something that was broken or wrong? → `fix`
- Does it make the internals better without changing what users see? → `refactor` or `perf`
- Does it only affect developers reading the codebase? → `docs`, `test`, `chore`, `style`, `build`, or `ci`

When a single commit touches multiple concerns, that's usually a sign it should be split into separate commits. If you truly can't split it, pick the type that describes the **dominant** effect.

---

## Type Definitions

### `feat` — New Feature

**Use when:** You are introducing functionality that did not exist before. This is user-facing or API-facing — something a consumer of your code can now do that they couldn't do before.

**Triggers a MINOR version bump** in semantic versioning (e.g., 1.2.0 → 1.3.0).

```
feat(cart): add quantity selector to product listing
feat(api): expose /v2/users/search endpoint
feat(notifications): send email on order confirmation
```

**Do NOT use for:**
- Restoring something that was accidentally removed (that's `fix`)
- Rewriting existing code to work better without new capability (that's `refactor` or `perf`)

---

### `fix` — Bug Fix

**Use when:** You are correcting behavior that was wrong, broken, or inconsistent with the documented contract. This is what most day-to-day debugging work produces.

**Triggers a PATCH version bump** in semantic versioning (e.g., 1.2.0 → 1.2.1).

```
fix(auth): prevent token refresh loop on expired sessions
fix(ui): stop dropdown from closing on internal click
fix(payments): handle null response from Stripe webhook
```

**Do NOT use for:**
- Adding missing features (that's `feat`)
- Fixing tests that were wrong (that's `test`)
- Fixing typos in comments (that's `docs` or `style`)

---

### `docs` — Documentation

**Use when:** Only documentation changes. This includes README files, inline code comments, JSDoc/TSDoc annotations, wiki pages, and any other written material that explains the code.

**No version bump.**

```
docs(api): document rate limiting headers in REST guide
docs(readme): add Docker setup instructions
docs(auth): clarify token expiry behavior in JSDoc
```

**Do NOT use for:**
- Changing code alongside docs (split the commit)
- Updating auto-generated docs via code changes (that's the underlying type)

---

### `style` — Code Style / Formatting

**Use when:** You made changes that do not affect the meaning or behavior of the code at all — only how it looks. This covers formatting, whitespace, indentation, semicolons, quote styles, and similar cosmetic changes, usually applied by a linter or formatter.

**No version bump.**

```
style(components): apply prettier formatting across Button files
style: convert single quotes to double quotes in config files
style(api): fix indentation in route handlers
```

**Do NOT use for:**
- CSS/visual styling changes (that's `feat` or `fix` depending on context)
- Any change that alters runtime behavior even slightly

---

### `refactor` — Code Restructuring

**Use when:** You are changing the internal structure of code — renaming variables, extracting functions, reorganizing modules, simplifying logic — without adding features or fixing bugs. The external behavior remains identical.

**No version bump.**

```
refactor(auth): extract token validation into standalone utility
refactor(db): consolidate duplicate query builder patterns
refactor(ui): split monolithic Dashboard component into subcomponents
```

**Do NOT use for:**
- Performance improvements with measurable impact (that's `perf`)
- Changes that subtly alter behavior (be honest — that's probably `fix` or `feat`)

---

### `perf` — Performance Improvement

**Use when:** You made a change specifically to improve speed, memory use, or resource efficiency, and the external behavior is unchanged. This is a specialized form of refactor where the motivation is measurable performance gain.

**No version bump** (unless it's also a breaking change).

```
perf(query): add index on users.email to speed up login lookup
perf(images): lazy-load product thumbnails on category pages
perf(cache): memoize expensive tax calculation per session
```

**Do NOT use for:**
- Refactors that might incidentally be faster (use `refactor`)
- Build tool optimizations (use `build`)

---

### `test` — Tests

**Use when:** You are adding new tests, fixing broken tests, updating test fixtures, or reorganizing test files. No production source code changes.

**No version bump.**

```
test(auth): add unit tests for refresh token edge cases
test(api): add integration test for 404 on missing user
test(cart): fix flaky snapshot test for empty state
```

**Do NOT use for:**
- Changes to production code alongside tests (split the commit, or use the production change's type)
- Test configuration changes (that's `build` or `chore`)

---

### `build` — Build System / Dependencies

**Use when:** You modified the build system, bundler configuration, package manager files, or external dependencies. This includes `package.json`, `yarn.lock`, `webpack.config.js`, `tsconfig.json`, `Makefile`, `requirements.txt`, `Cargo.toml`, etc.

**No version bump** (unless a dependency upgrade introduces new capability or breaks something).

```
build(deps): upgrade React from 18.2 to 18.3
build(webpack): enable tree shaking for production bundles
build: add path aliases to tsconfig for cleaner imports
```

**Do NOT use for:**
- CI/CD pipeline changes (that's `ci`)
- Scripts that run as part of the app itself (that's `chore` or `feat`)

---

### `ci` — Continuous Integration / Delivery

**Use when:** You changed CI/CD configuration files and scripts. GitHub Actions workflows, GitLab CI YAML, CircleCI config, Dockerfile, docker-compose for test environments, deployment scripts, etc.

**No version bump.**

```
ci: add Node 20 to test matrix
ci(deploy): automate staging deployment on merge to main
ci: cache node_modules to reduce pipeline run time
```

**Do NOT use for:**
- Build tool config (that's `build`)
- Application Dockerfile used in production (that might be `build` or `feat`)

---

### `chore` — Maintenance

**Use when:** None of the other types fit. This is the catch-all for maintenance work that affects the development environment but not the application's users. Updating `.gitignore`, rotating secrets in a secrets manager, running a codemod, updating linting rules.

**No version bump.**

```
chore: add .DS_Store to .gitignore
chore(deps): remove unused lodash dependency
chore: update ESLint config to enforce no-console rule
```

**Do NOT use for:**
- Anything that changes what the application does, even slightly

---

### `revert` — Revert a Previous Commit

**Use when:** You are explicitly undoing a previous commit. The description should reference the commit being reverted.

**Version bump depends on what was reverted.**

```
revert: feat(auth): add OAuth2 login flow

This reverts commit a3f9c21 due to a regression in session handling
on mobile clients discovered in QA.
```

The body should always explain *why* the revert was necessary.

---

### `schema` — Data Schema / Model Changes

**Use when:** You modified a database schema, data migration, ORM model definition, GraphQL schema, or any change to the shape of persistent data. This type makes schema changes immediately visible in the git log, which is critical for teams managing database migrations.

**No version bump** (unless it breaks an existing API contract).

```
schema(users): add email_verified boolean column with default false
schema(orders): rename total_price to amount for consistency
schema(products): drop deprecated sku_legacy column
```

**Do NOT use for:**
- Seed data changes (that's `chore` or `fix`)
- ORM query changes without model changes (that's `refactor` or `perf`)

---

## Quick-Decision Flowchart

```
Is it new functionality a user/consumer can now use?
  └─ Yes → feat

Is it fixing something that was broken or wrong?
  └─ Yes → fix

Is it only about how the code looks (formatting)?
  └─ Yes → style

Is it restructuring internals without behavior change?
  ├─ For speed/efficiency → perf
  └─ For clarity/structure → refactor

Is it only about docs, comments, or READMEs?
  └─ Yes → docs

Is it only about tests?
  └─ Yes → test

Is it about build tools, bundlers, or dependencies?
  └─ Yes → build

Is it about CI/CD pipelines or deployment scripts?
  └─ Yes → ci

Is it a database/model/schema change?
  └─ Yes → schema

Is it undoing a previous commit?
  └─ Yes → revert

None of the above?
  └─ chore
```

---

## Semantic Versioning Impact Summary

| Type | SemVer Bump | Notes |
|---|---|---|
| `feat` | MINOR (1.X.0) | New capability added |
| `feat!` / `fix!` | MAJOR (X.0.0) | Breaking change |
| `fix` | PATCH (1.0.X) | Backward-compatible bug fix |
| `perf` | PATCH (1.0.X) | If released as a fix |
| All others | None | Internal / no consumer impact |

A `BREAKING CHANGE:` footer on **any** type triggers a MAJOR bump regardless of the type prefix.
