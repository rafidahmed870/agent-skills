# Commit Body Writing Guide

The subject line tells you *what* changed. The body tells you *why* it changed, *what problem* it solves, and *what a reviewer needs to know* to understand it. Most commits don't need a body — but the ones that do really need it.

This guide teaches you how to decide when to write a body, and how to write one that actually helps.

---

## When a Body Is Needed

Write a body when any of the following are true:

- **The subject line alone doesn't explain the motivation.** A reader seeing `fix(cache): change TTL from 15m to 2m` doesn't know *why*.
- **The change is non-obvious from the diff.** If a reviewer would need to understand the before state to make sense of the after state, explain it.
- **There are trade-offs or alternatives the reviewer should know about.** Why this approach and not another one?
- **There's a risk or known limitation.** Something that might need follow-up work.
- **The fix or feature has an interesting root cause.** The story behind a bug is often more valuable than the fix itself.
- **Migration steps are required.** What does a developer need to do when they pull this commit?
- **The change reverts or replaces something.** Why was the previous approach insufficient?

**When a body is NOT needed:**
- The subject line is fully self-explanatory: `docs(readme): fix typo in installation section`
- The change is cosmetic: `style: apply prettier formatting`
- The diff itself is a complete explanation: `chore: add .DS_Store to .gitignore`

---

## The Core Structure

A commit body has three optional parts. Use as many as the change warrants.

```
<subject line>

<problem or context paragraph>

<solution or change paragraph>

<implications, trade-offs, or next steps>
```

None of these has a fixed label — you don't write "Problem:" or "Solution:" as headings. Just write prose paragraphs that flow naturally.

---

## The Before/After Template

This is the most reliable template for most commit bodies. It answers the reader's natural questions in order.

```
<subject line>

Before this change, <describe the old behavior and why it was a problem>.

<Explain what the change does and how it solves the problem>. <Add any
context about why this specific approach was chosen over alternatives,
if relevant>.

<Optional: Note limitations, follow-up tasks, migration steps, or risks>.
```

### Example

```
fix(cache): reduce permission cache TTL from 15 minutes to 2 minutes

Before this change, permission changes made by an admin took up to 15
minutes to take effect for active users, because the permissions cache
used a 15-minute TTL keyed by user ID.

The TTL is now 2 minutes. This was chosen as a balance between
stale-permission risk and cache effectiveness — sub-second lookups
remain the common case, while permission changes propagate within an
acceptable window for the security team's requirements.

A future improvement would be to invalidate the cache on explicit role
changes rather than relying on TTL expiry. That work is tracked in #841.
```

---

## Writing the Problem Paragraph

The problem paragraph does the most important work. It gives the reader the *before state* — the context that makes the change make sense.

**Be specific about the problem.** Don't write "there was a performance issue." Write "report generation was running a full table scan on the orders table (now 4.2M rows), causing page load times of 8–12 seconds."

**Include what the user/developer experienced.** "Users saw a 503 error when..." or "Running `npm run build` on Node 20 threw..."

**Mention how the problem was discovered**, if relevant. "Found during load testing" or "Reported by enterprise customers using SSO" sets stakes and helps triage future related issues.

### Strong vs. weak problem paragraphs

**Weak:**
> There was a bug with the token system that caused issues for users.

**Strong:**
> When a user's access token expired mid-session, the token refresh call
> would succeed but the original request was retried with the old (expired)
> token stored in a closure rather than the newly issued one. The user saw
> a 401 error and was silently logged out.

---

## Writing the Solution Paragraph

The solution paragraph explains what the change does and why this approach was chosen.

**Don't restate the diff.** The reviewer can read the diff. Write what the diff *means*.

**Explain the mechanism, not the mechanics.** "The refresh response now updates the token store before retrying the original request" is more useful than "I added `tokenStore.set(newToken)` before `retry(originalRequest)`."

**Acknowledge trade-offs honestly.** If you chose a simple fix over the ideal fix because the ideal fix would take three sprints, say so. Future engineers will appreciate the honesty.

### Strong vs. weak solution paragraphs

**Weak:**
> Fixed the issue by updating the token refresh logic.

**Strong:**
> The token refresh handler now awaits the token store update before
> issuing the retry, ensuring the retry request uses the fresh token.
> An alternative approach (using an axios interceptor to globally handle
> 401s) was considered but rejected because it would have required
> refactoring three separate API clients. This targeted fix resolves the
> regression introduced in v2.4.1 with minimal surface area.

---

## Writing the Implications Paragraph

The third paragraph is for anything the reviewer needs to do or know that isn't obvious from the change itself.

**Migration steps:** What does a developer need to run, change, or update when pulling this commit?
```
Run `yarn db:migrate` before starting the dev server. The migration adds
a non-nullable column with a default, so no data backfill is required.
```

**Follow-up work:**
```
This commit resolves the immediate crash but doesn't address the underlying
N+1 query in the user loader. That's tracked in #923.
```

**Known limitations:**
```
This cache invalidation strategy works for single-instance deployments.
Multi-instance deployments will still see stale permissions between instances
until a Redis-backed invalidation channel is implemented (#1024).
```

**Testing instructions** (when automated tests don't cover everything):
```
To verify manually: log in as an admin, change a user's role, then confirm
the permission change takes effect within 2 minutes without requiring logout.
```

---

## Formatting Rules

- **Wrap lines at 72 characters.** Most `git log` viewers and terminal widths handle 72 comfortably. Don't write paragraphs as single 300-character lines.
- **Use blank lines between paragraphs.** A single blank line separates paragraphs. No headers, no bullets (unless a list genuinely helps).
- **No markdown in the body.** The commit body is plain text. `**bold**` will render literally in `git log`. Use plain emphasis through word choice instead.
- **Write in full sentences.** Not bullet points unless you have a genuine list (e.g., "Migration steps: 1. ... 2. ...").
- **Present tense, active voice.** "The cache now invalidates..." not "The cache will be invalidated..." or "Cache invalidation was added..."

---

## The Footers Section

Footers come after the body, separated by a blank line. They are structured tokens, not prose.

### Issue references
```
Closes #482
Fixes #719
Resolves #301
Refs #923       # references but doesn't close
```
Use `Closes` / `Fixes` / `Resolves` to automatically close the linked issue when the commit is merged. Use `Refs` to link without closing.

### Breaking change footer
```
BREAKING CHANGE: The `getUser(id)` function now requires a second
`tenantId` parameter. Update all callers to pass the current tenant ID.
```
The breaking change description should include:
1. What specifically broke (which API, which parameter, which behavior)
2. What callers need to do to update

### Co-authors (for pair programming or AI assistance)
```
Co-authored-by: Alice Chen <alice@example.com>
```

### Reviewed-by (for formal review tracking)
```
Reviewed-by: Bob Smith <bob@example.com>
```

### Full example with all sections
```
feat(subscriptions): add proration support for mid-cycle plan changes

Previously, plan changes only took effect at the start of the next
billing cycle. Customers who wanted to upgrade mid-cycle had to wait
up to 29 days for the change to apply, leading to support tickets and
churn from time-sensitive use cases.

Proration is now calculated at the moment of plan change using Stripe's
built-in proration preview. The prorated amount (positive or negative)
is applied as a credit or charge on the customer's next invoice. The
calculation logic lives in `BillingService.calculateProration()` and
is covered by unit tests with snapshot assertions.

The proration window is capped at 90 days per Stripe's API limits. Plan
changes older than 90 days still apply without proration. This edge case
is documented in the API response with a `proration_applied: false` field.

Closes #301
Refs #445
```

---

## Common Body Anti-Patterns

**Restating the diff:**
```
# Bad — you can read this in the diff
Added a null check before accessing user.address.city.
Changed the status code from 500 to 404.
```

**Being vague about the problem:**
```
# Bad — no useful information
Fixed some issues with the authentication flow.
```

**Unnecessary humility or apology:**
```
# Bad — unprofessional and wastes space
Sorry this is a bit hacky, ran out of time to do it properly.
I know this isn't the best approach but it works for now.
```

**Describing implementation mechanics instead of meaning:**
```
# Bad — this is what the diff says, not what it means
Moved the tokenStore.set() call from line 47 to line 52 and wrapped
it in an await expression.
```

**Future tense:**
```
# Bad
This will prevent the race condition.

# Good
This prevents the race condition by ensuring the token store is updated
before the retry fires.
```

---

## Quick Body Template

When you're unsure what to write, fill in this template:

```
<subject>

Before this change, <what was happening / what was broken / what was missing>.
<How this was discovered or who reported it, if relevant>.

<What this change does>. <Why this approach was chosen, if non-obvious>.

<What reviewers or future developers need to know: migration steps,
limitations, follow-up work, manual testing instructions>.

<Closes/Fixes #issue — if applicable>
```

Delete any line that doesn't add information for this specific commit. A good body is exactly as long as it needs to be — no more.
