# Commit Ordering Guide

The order in which you create commits matters. A well-ordered history tells a coherent story — each commit builds on the previous one, and the codebase is in a working state after every single commit. A poorly ordered history is confusing, can break bisect, and makes cherry-picking dangerous.

---

## Why Ordering Matters

Consider a feature that adds a new API endpoint backed by a new database table:

**Wrong order:**
```
1. feat(api): add GET /users/exports endpoint
2. schema(users): add exports table
```
Commit 1 references a table that doesn't exist yet. If anyone checks out commit 1 alone, the app is broken.

**Right order:**
```
1. schema(users): add exports table
2. feat(api): add GET /users/exports endpoint
```
Now each commit is independently valid.

---

## The Foundational Rule

> **Dependencies come before dependents.**
> If commit B relies on something introduced in commit A, commit A must come first.

This is a dependency graph (DAG) problem. Build the graph, then commit in topological order.

---

## Building the Dependency Graph

For each group of changes, ask: *"Does this change require anything else in this batch to already exist?"*

```
Schema changes (new tables, columns)
  └─ Required by: ORM model updates
      └─ Required by: Service layer changes
          └─ Required by: API/route layer changes
              └─ Required by: Tests
                  └─ Required by: Documentation
```

This isn't always a perfect tree — sometimes changes are parallel. The key is identifying what blocks what.

---

## Standard Ordering by Commit Type

When in doubt, use this default ordering:

### Tier 1 — Foundation (always first)
These changes create things that other changes depend on.

| Order | Type | Why First |
|---|---|---|
| 1st | `schema` | Tables/columns must exist before models or queries use them |
| 1st | `build` | Dependencies must be installed before code uses them |
| 1st | `ci` | Pipeline changes are independent but should be first if they affect the build |
| 1st | `chore` | Config, .gitignore — foundational setup |

### Tier 2 — Core Logic
These changes implement the actual work but depend on Tier 1.

| Order | Type | Why Second |
|---|---|---|
| 2nd | `feat` | New feature code, depends on schema and deps |
| 2nd | `fix` | Bug fixes, depends on schema and deps |
| 2nd | `refactor` | Restructuring, depends on schema and deps |
| 2nd | `perf` | Performance improvements, depends on existing logic |

### Tier 3 — Verification
These changes validate Tier 2.

| Order | Type | Why Third |
|---|---|---|
| 3rd | `test` | Tests exercise code from Tier 2 |

### Tier 4 — Documentation
These changes explain what was built in Tier 2.

| Order | Type | Why Last |
|---|---|---|
| 4th | `docs` | Docs describe the final state; write them last |
| 4th | `style` | Formatting passes run after logic is finalized |

---

## Worked Example: Full Feature

**Scenario:** Adding a password reset feature.

**Changed files:**
```
src/db/migrations/009_add_reset_tokens_table.sql   (new)
src/models/ResetToken.ts                            (new)
src/services/authService.ts                         (modified)
src/routes/auth.ts                                  (modified)
src/email/templates/passwordReset.html              (new)
tests/auth/resetPassword.test.ts                    (new)
docs/api/auth.md                                    (modified)
package.json                                        (modified — added nodemailer)
```

**Dependency analysis:**
```
package.json (nodemailer) ──────────────────► needed by authService.ts
migrations/009.sql ────────────────────────► needed by ResetToken.ts
ResetToken.ts ──────────────────────────────► needed by authService.ts
authService.ts ─────────────────────────────► needed by routes/auth.ts
email/templates/passwordReset.html ─────────► needed by authService.ts
routes/auth.ts ──────────────────────────────► needed by tests
tests/ ───────────────────────────────────────► validates everything above
docs/ ────────────────────────────────────────► documents final API
```

**Correct commit order:**
```
1. build(deps): add nodemailer for transactional email
2. schema(auth): add password_reset_tokens table
3. feat(auth): add ResetToken model and token generation service
4. feat(auth): add password reset request and confirmation endpoints
5. feat(email): add password reset email template
6. test(auth): add integration tests for password reset flow
7. docs(api): document password reset endpoints
```

Each commit in this order leaves the codebase in a coherent state.

---

## Ordering Within the Same Type

When you have multiple `feat` commits, order them by dependency:

```
# Wrong — users endpoint uses auth middleware that doesn't exist yet
1. feat(users): add GET /users/:id endpoint
2. feat(auth): add JWT middleware

# Right
1. feat(auth): add JWT middleware
2. feat(users): add GET /users/:id endpoint using auth middleware
```

For independent features (no dependency between them), order by:
1. Foundational/core features before peripheral ones
2. Backend before frontend
3. Alphabetical if truly independent

---

## Ordering `fix` Commits

Bug fixes often need to be ordered carefully when they unblock other fixes:

```
# If Fix B depends on Fix A:
1. fix(db): add missing index preventing query from running
2. fix(api): restore search endpoint that was timing out

# If fixes are independent, order by impact (most critical first):
1. fix(payments): prevent duplicate charge on retry
2. fix(ui): fix button alignment on mobile
```

---

## Parallel Changes (No Dependency)

When changes are truly independent — different features, different scopes, no shared code — ordering is flexible. Use this tiebreaker:

1. **Impact on users** — changes that users will notice first should come first
2. **Risk level** — riskier changes (schema, breaking) early for easier bisect
3. **Logical narrative** — tell the story in a natural sequence

---

## Special Ordering Cases

### Schema + Application Code in the Same PR
Schema migrations can be run independently of code deployments in production, but in the commit history they should still be ordered correctly:

```
1. schema(users): add preferences JSON column
2. feat(users): expose user preferences via GET /users/me
3. feat(users): add preference update endpoint PATCH /users/me/preferences
```

### Reverting and Re-applying
If you're reverting something and then fixing it:
```
1. revert: feat(notifications): add push notification support
2. fix(notifications): resolve memory leak in notification service
3. feat(notifications): re-add push notification support with fixed service
```

The revert comes first so the broken code doesn't persist in history.

### Hotfixes Within a Feature Branch
If you're on a feature branch and need to fix a bug that pre-existed:
```
1. fix(auth): handle null user object in permission check   ← fix first
2. feat(auth): add role-based access control                ← feature second
```
This makes the fix cherry-pickable to `main` without taking the incomplete feature with it.

---

## Detecting Ordering Problems Before Committing

Before finalizing the commit plan, run this mental check:

**For each commit in your planned order**, ask:
- *"If I checked out the repo at exactly this commit, would the app/tests work?"*
- *"Does this commit reference anything that hasn't been committed yet?"*
- *"Would a developer reading just this commit understand what it's doing?"*

If any answer is "no", reorder.

---

## Communicating Order to the User

When presenting the commit preview, show the order explicitly and explain the rationale if it's non-obvious:

```
Here's what I'm about to commit, in this order:

  1. build(deps): add argon2 password hashing library
     (must come first — the auth code needs this package)

  2. schema(users): add password_hash column, remove plaintext_password
     (schema change must precede the model and service changes)

  3. feat(auth): migrate password storage to argon2 hashing
     (depends on the new column and package)

  4. test(auth): add tests for argon2 password verification
     (tests run against the new implementation)

  5. docs(security): document password hashing upgrade in CHANGELOG

Shall I proceed in this order?
```

Always explain the ordering when it's not alphabetical or obvious. Users who understand the order can spot mistakes before the commits are made.

---

## When the User Specifies a Different Order

If the user wants commits in a different order than what your dependency analysis suggests, **tell them the risk**:

> "You've asked to commit `feat(api)` before `schema(db)`. The API code depends on the new table introduced in the schema commit — if someone checks out the history between those two commits, the app will be broken. I'd recommend committing the schema first. Want to proceed with your order anyway, or swap them?"

Respect their decision. Record the order they chose. Don't silently reorder.
