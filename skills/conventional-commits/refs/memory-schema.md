# Session Memory Schema

This file defines the memory model for the conventional-commits skill. The agent uses these keys to store user preferences within a session, so that once a preference is established, it doesn't need to be asked for again.

---

## Why Session Memory Matters

Every time a user has to repeat themselves — re-specify their preferred scope, re-explain that they only want to commit existing files, re-confirm that they don't need a preview — that's friction. This skill is designed to eliminate that friction by remembering context across multiple commit operations within the same session.

The rule is simple: **if a preference was set during this session, use it.** Only ask again if the user explicitly changes it or asks you to reset.

---

## Memory Keys

### `commit_scope`

**Type:** `string | null`
**Default:** `null`

The user-defined scope label to apply to all commits in this session. When set, every commit uses this scope regardless of which files are changed.

**Set when the user says things like:**
- "commit everything under the `auth` scope"
- "use `payments` as the scope for all commits today"
- "scope is `api`"

**Example value:** `"auth"`, `"payments"`, `"ui"`, `"api/v2"`

**Behavior when set:**
- Skip automatic scope detection
- Apply this scope to every commit message: `<type>(auth): ...`
- Do not ask about scope again

**Reset when the user says:**
- "clear the scope"
- "detect scope automatically from now on"
- "no fixed scope"

---

### `commit_mode`

**Type:** `"grouped" | "single"`
**Default:** `"grouped"` (when multiple scopes are detected)

Controls whether changes are grouped into multiple commits by scope/context, or batched into a single commit.

**Set when the user says things like:**
- "group by feature area" → `"grouped"`
- "one commit per context" → `"grouped"`
- "just one commit for everything" → `"single"`
- "don't split commits" → `"single"`
- "single commit mode" → `"single"`

**Behavior:**

`"grouped"`:
- Analyze all changed files
- Group them by logical domain (auth, api, ui, db, etc.)
- Create one commit per group
- Each commit has its own type and scope

`"single"`:
- Treat all changes as one batch
- Create exactly one commit
- Use the most dominant change type
- Scope is optional (omit if the user said no scope grouping)

**Reset when the user says:**
- "switch back to grouped commits"
- "one commit per area again"

---

### `scope_based`

**Type:** `boolean`
**Default:** `true`

Controls whether scope labels appear in commit messages at all. This is distinct from `commit_mode` — you can have a single commit with a scope, or multiple commits without scopes.

**Set when the user says things like:**
- "include scope in messages" → `true`
- "no scope labels" → `false`
- "skip the scope part" → `false`
- "commit without scope" → `false`

**Behavior when `false`:**
- Commit format becomes: `<type>: <description>` (no parenthetical scope)
- Applies to all commits for the rest of the session

---

### `existing_only`

**Type:** `boolean`
**Default:** `false`

Controls whether the agent stages only files that are already tracked by git (modified/deleted), or whether it also stages untracked new files.

**Set when the user says things like:**
- "only commit existing files" → `true`
- "don't add new files" → `true`
- "only tracked changes" → `true`
- "commit everything including new files" → `false`
- "stage all files" → `false` (default behavior)

**Behavior when `true`:**
- Run `git diff --name-only` and `git diff --cached --name-only`
- Only stage files from that list
- Do NOT run `git add .` or stage any untracked files
- Silently skip untracked files (or mention them if asked)

**Behavior when `false`:**
- Run `git status --short` to find all changes
- Stage everything (or everything matching the user's file filter)

---

### `skip_preview`

**Type:** `boolean`
**Default:** `false`

Controls whether the agent shows the planned commit messages and waits for confirmation before executing.

**Set when the user says things like:**
- "just do it" → `true`
- "no need to confirm" → `true`
- "auto-commit, don't ask" → `true`
- "show me before committing" → `false`
- "always preview first" → `false`

**Behavior when `true`:**
- Skip the "Here's what I'm about to commit, shall I proceed?" step
- Execute commits immediately after generating messages
- Still show the summary after completion

**Behavior when `false`** (default):
- Always show the full plan before executing
- Wait for explicit user confirmation

**Note:** Even with `skip_preview: true`, always show the post-commit summary.

---

### `last_scopes_used`

**Type:** `string[]`
**Default:** `[]`

A record of the scope labels used in the most recent commit operation. Useful for suggesting consistent scopes in follow-up commits.

**Updated automatically** after each commit session completes.

**Example value:** `["auth", "api", "docs"]`

**How it's used:**
- When auto-detecting scopes in the next commit, bias toward these labels if the same files appear
- If the user asks "what scope did we use last time?", read from this key

---

### `last_commit_types_used`

**Type:** `string[]`
**Default:** `[]`

The commit types used in the most recent operation.

**Updated automatically** after each commit session.

**Example value:** `["feat", "fix", "docs"]`

---

## Memory Lifecycle

```
Session starts
  └─ All keys initialized to their defaults

User gives first commit instruction
  └─ Agent checks all keys
  └─ Asks only for keys that are null/unset AND cannot be inferred
  └─ Stores any preferences expressed in the user's message

Subsequent commit instructions in the same session
  └─ Agent reads stored keys
  └─ Skips questions for already-set keys
  └─ Applies stored preferences automatically

User explicitly changes a preference
  └─ Update the relevant key
  └─ Confirm the change: "Got it — I'll use single commit mode from now on."

Session ends
  └─ All memory is discarded (memory is session-scoped, not persistent)
```

---

## Preference Detection Examples

The agent should infer preferences from natural language, not just explicit commands. Here's how common phrasings map to memory keys:

| User Says | Key Set | Value |
|---|---|---|
| "commit only the files I've already edited" | `existing_only` | `true` |
| "group by feature" | `commit_mode` | `"grouped"` |
| "one commit, no splitting" | `commit_mode` | `"single"` |
| "no scope labels please" | `scope_based` | `false` |
| "just go ahead, no need to confirm" | `skip_preview` | `true` |
| "use 'auth' as scope" | `commit_scope` | `"auth"` |
| "commit everything" | `existing_only` | `false` |
| "always show me the plan first" | `skip_preview` | `false` |
| "clear the fixed scope" | `commit_scope` | `null` |

---

## Conflict Resolution

If the user's current message contradicts a stored preference, the **current message wins** and the stored preference is updated.

Example:
- Session memory has `commit_mode: "grouped"`
- User says: "just one commit this time"
- Action: Create a single commit, then update `commit_mode` to `"single"` for the rest of the session
- Confirm: *"Switching to single commit mode."*

If the change seems temporary ("just this time"), keep the original stored value and don't update memory. Use judgment based on whether the user said "this time" / "just now" vs. a general preference statement.
