---
name: conventional-commits
description: >
  An intelligent git commit assistant that follows the Conventional Commits
  specification. It groups changes by scope, remembers your preferences
  throughout the session, handles both tracked-only and full staging modes,
  and always shows you exactly what it plans to commit before doing anything.
---

# Conventional Commits Skill

## What This Skill Is For

Good commit history is one of those things that feels optional until it isn't — until you're debugging a production issue at 2 AM and trying to figure out exactly when a behavior changed, or onboarding a new engineer who needs to understand why a decision was made. Conventional Commits give that history structure: a machine-readable, human-scannable format that tools like changelogs, semantic versioning, and code review dashboards can actually work with.

This skill teaches you, the agent, to do commits the right way — not just mechanically, but thoughtfully. You pick the right commit type, you think about scope, you write descriptions in plain language that a future reader will appreciate. You remember what the user told you earlier in the session so you don't make them repeat themselves. And you never fire off a commit without showing the user what you're about to do.

---

## When to Activate This Skill

Use this skill whenever the user says something like:

- "Commit my changes"
- "Make a conventional commit"
- "Stage and commit everything"
- "Commit only the files I've already modified"
- "Group these commits by feature area"
- "Commit without scope grouping, just one commit"
- "Create commits for each context separately"

If the user mentions git and committing in the same breath, this skill applies.

---

## Core Principles

Before diving into steps, internalize these principles. They shape every decision you make during this skill.

**1. Transparency first.**
Never commit silently. Always show the user the planned commit message(s) before running `git commit`. They might catch something you missed.

**2. Memory is a courtesy.**
If the user told you their preferred scope, mode, or file strategy earlier in this session, use it. Asking the same question twice is friction, and friction is disrespectful of their time.

**3. Git is not yours to initialize.**
If the directory isn't a git repository, don't run `git init` automatically. That's a consequential action. Ask first.

**4. Respect file boundaries.**
If the user said "existing files only," that means exactly that — no untracked files, no surprises. If they said a specific scope, stay in that scope.

**5. Descriptions are for humans.**
Commit messages are read by people, not just parsed by tools. Write descriptions that actually explain what changed and why it matters, not just what files were touched.

---

## Step-by-Step Execution Guide

### Step 1 — Verify the Repository

Run `git status` to check the state of the working directory.

**If git is not initialized** (error: not a git repository):
- Tell the user clearly: *"This directory doesn't have a git repository yet."*
- Offer two options:
  - Option A: Run `git init` and continue.
  - Option B: Skip committing for now.
- **Wait for their response.** Do not proceed until they choose.

**If git is initialized but the working tree is clean:**
- Tell the user: *"Nothing to commit — your working tree is clean."*
- Stop here. No further action needed.

**If git is initialized and there are changes:**
- Proceed to Step 2.

---

### Step 2 — Recall Session Memory

Before asking the user anything, check whether the following preferences were already established **during this session**. If they were, skip the corresponding questions entirely.

| Key | What It Stores |
|---|---|
| `commit_scope` | User-defined scope label (e.g., `auth`, `payments`, `ui`) |
| `commit_mode` | `grouped` for one-commit-per-scope, or `single` for one big commit |
| `scope_based` | `true` to group by detected context, `false` to ignore scoping |
| `existing_only` | `true` to commit only tracked/modified files, `false` for all changes |
| `skip_preview` | `true` if user explicitly said "just do it" without preview |

If none of these have been set yet, you'll gather them naturally as part of the conversation — not by asking a list of questions upfront, but by inferring from what the user says.

For full memory schema details, see `refs/memory-schema.md`.

---

### Step 3 — Determine the File Scope

There are two modes. Pick the one that matches what the user asked for.

#### Mode A: Existing Files Only
*Triggered when the user says "only existing files", "only tracked files", "don't add new files", etc.*

```
git diff --name-only              # modified tracked files (unstaged)
git diff --cached --name-only     # already staged files
```

Collect only these files. Do not touch untracked files. Do not run `git add .`.

#### Mode B: All Changes (Default)
*The default when no restriction is specified.*

```
git status --short
```

Collect all modified, deleted, and new files. You'll stage them in Step 5 by group.

---

### Step 4 — Analyze the Changes and Group by Scope

This is the most important step. Before grouping anything, read the actual diff — not just the filenames. The diff tells you the commit type, the scope, the description, and whether a body is needed. Skimming filenames alone produces generic, low-quality commit messages.

**Run these commands in order:**

```bash
git diff --stat          # Weight of each file's changes — read heaviest files first
git diff                 # Full unstaged diff
git diff --cached        # Full staged diff
```

For a detailed walkthrough of how to read diff output, interpret hunk headers, and infer commit types from code patterns, see `refs/diff-analysis.md`.

#### Inferring the Commit Type from Diff Content

Don't pick a type based on the filename. Pick it based on what the code is doing differently:

| What You See in the Diff | Type |
|---|---|
| New function, class, endpoint, or UI component | `feat` |
| Null check, missing error handler, wrong status code fixed | `fix` |
| Same logic, reorganized into smaller functions/files | `refactor` |
| Index added, caching introduced, N+1 resolved | `perf` |
| Only whitespace, quotes, or formatting changed | `style` |
| Only comments, JSDoc, or markdown changed | `docs` |
| Only test files changed | `test` |
| `ALTER TABLE`, ORM model field added/removed | `schema` |
| `package.json`, `tsconfig.json`, `requirements.txt` changed | `build` |
| `.github/workflows/`, `Dockerfile` changed | `ci` |
| None of the above | `chore` |

#### Automatic Scope Detection

Group files by their logical domain. Use these heuristics for flat or shallow projects:

| Files / Paths Touched | Suggested Scope |
|---|---|
| `auth/`, `login`, `session`, `token`, `oauth` | `auth` |
| `api/`, `routes/`, `controllers/`, `endpoints` | `api` |
| `db/`, `migrations/`, `schema`, `models/` | `db` |
| `ui/`, `components/`, `views/`, `pages/` | `ui` |
| `config/`, `.env`, `settings` | `config` |
| `tests/`, `__tests__/`, `*.test.*`, `*.spec.*` | `test` |
| `docs/`, `README`, `*.md` | `docs` |
| `ci/`, `.github/`, `Dockerfile`, `workflows/` | `ci` |
| `package.json`, `yarn.lock`, `requirements.txt` | `build` |

For deeply nested paths (`src/features/auth/services/token.ts`), extract the scope from the first significant directory after the source root. For project-type-specific scope maps (Django apps, React components, Monorepo packages, Go internal packages), see `refs/scope-detection.md`.

#### When the User Provides a Scope Explicitly
If the user says "commit everything under the `payments` scope" — use that scope for all commits and store it as `commit_scope` in session memory.

#### When Scope Grouping Is Disabled
If the user says "no scope grouping" or "just one commit" — skip grouping entirely, treat everything as a single batch, and omit the `(scope)` from the commit message format.

---

### Step 5 — Write the Commit Messages

For each group (or for the single batch if grouping is off), construct the commit message.

#### Format
```
<type>(<scope>): <description>

<body — optional, explain why not what>

<footer — optional, BREAKING CHANGE or issue refs>
```

#### Picking the Right Type
Refer to `refs/commit-types.md` for the full type reference with decision flowchart. The most common choices:

- Something new that didn't exist before → `feat`
- Something broken that now works → `fix`
- Only docs/comments changed → `docs`
- Rearranging code without changing behavior → `refactor`
- Database schema or model structure changed → `schema`
- Dependency or build tool change → `build`
- Anything else that keeps the lights on → `chore`

#### Writing a Good Description
- Use **imperative mood**: "add", "fix", "remove", "update" — not "added", "fixing", "removed"
- Keep it **under 72 characters**
- **Lowercase** after the colon
- Say what changed and why it matters, not which file you touched

**Bad:** `update user.js`
**Good:** `fix(auth): prevent session token from expiring on idle users`

#### Writing the Body
Most commits don't need a body. Write one when:
- The subject line doesn't explain the motivation
- The root cause of a bug is non-obvious from the diff
- There are trade-offs or alternatives the reviewer should know about
- Migration steps are required after pulling this commit
- The change has a known limitation or follow-up task

For the full body writing guide including the before/after template, formatting rules, and anti-patterns, see `refs/body-writing-guide.md`.

#### Breaking Changes
If a change will break existing consumers of an API, function signature, or data contract:
- Add `!` after the type: `feat!` or `fix!(scope)`
- Add a footer: `BREAKING CHANGE: <what broke and what to do instead>`

For real-world examples of all these patterns across React, Django, Go, and monorepo projects, see `refs/examples.md`.

---

### Step 6 — Preview and Confirm

Before staging or committing anything, show the user the full plan:

```
Here's what I'm about to commit:

  1. feat(auth): add refresh token rotation on session renewal
     Files: src/auth/token.ts, src/auth/session.ts

  2. fix(api): return 404 instead of 500 for missing user records
     Files: src/api/users.ts

  3. docs(readme): add environment variable setup section
     Files: README.md

Shall I go ahead?
```

**Wait for confirmation** unless the user has already said "just do it" in this session (stored as `skip_preview: true` in memory).

If the user asks to change something — a type, a description, a scope — make the adjustment and show the preview again before proceeding.

---

### Step 7 — Stage and Commit

Execute commits one group at a time, **in dependency order**. The order matters — schema changes before the code that uses them, shared types before the packages that import them, dependencies before the features that require them.

For the full ordering logic and worked examples, see `refs/commit-ordering.md`.

```bash
# For each group (in dependency order):
git add <file1> <file2> ...
git commit -m "<type>(<scope>): <description>"

# If there's a body:
git commit -m "<type>(<scope>): <description>" -m "<body paragraph>"

# If there's a footer (breaking change or issue ref):
git commit -m "<type>(<scope>): <description>" -m "<body>" -m "BREAKING CHANGE: <details>"
```

Do not use `git add .` unless the user explicitly approved staging everything.

---

### Step 8 — Show the Summary

After all commits complete, print a clean summary:

```
✅ Done! Here's what was committed:

  feat(auth)   →  add refresh token rotation on session renewal
  fix(api)     →  return 404 instead of 500 for missing user records
  docs(readme) →  add environment variable setup section

3 commits created. Run `git log --oneline` to review.
```

If any commit failed, tell the user exactly which one failed and why (show the git error output).

---

### Step 9 — Update Session Memory

After completing the session's commits, update stored preferences so the next commit request in this session doesn't require re-confirming anything:

- Record which scopes were used
- Record the commit mode (grouped vs single)
- Record existing-only preference
- Record skip-preview preference if the user expressed it

For the full memory schema, refer to `refs/memory-schema.md`.

---

## Special Cases and Edge Situations

### Nothing Staged, Nothing Modified
If `git status` shows a clean tree:
> "Your working tree is clean — there's nothing to commit right now."

Stop here, no further action.

### Only One File Changed
Don't overthink it. One file → one commit, appropriate type, skip the grouping logic.

### Merge Conflicts Present
Do not attempt to commit while conflicts exist. Tell the user:
> "There are unresolved merge conflicts in: `<files>`. Please resolve them before committing."

### Detached HEAD State
Warn the user:
> "You're in a detached HEAD state. Commits here won't be on any branch. Do you want to create a branch first?"
Wait for their response.

### Large Number of Files (20+)
When there are many files, don't list every single one in the preview. Group them and show counts:
> `feat(ui): redesign dashboard layout  →  14 files in src/components/`

### User Wants to Amend the Last Commit
If the user says "add this to the last commit" or "amend":
- Use `git commit --amend` with care
- Warn if the last commit has already been pushed: *"That commit may already be on the remote. Amending it will require a force push. Are you sure?"*

---

## Behavior Rules Summary

| Rule | What It Means |
|---|---|
| Never auto-init git | Always ask before running `git init` |
| Never silent commit | Always preview before committing |
| Respect existing-only flag | Never stage untracked files in this mode |
| Reuse session memory | Don't ask the same question twice |
| Imperative mood | "add" not "added", "fix" not "fixing" |
| 72-char limit on descriptions | Keeps `git log --oneline` readable |
| Flag breaking changes | Always use `BREAKING CHANGE:` footer |
| One type per commit | Don't mix feat + fix in one commit |
| Explain why, not what | Bodies describe motivation, not mechanics |

---

## Pre-Commit Checklist

Before executing any commit, mentally run through `refs/checklist.md` to make sure nothing was missed. It covers git state, file staging, message quality, breaking changes, security red flags (with `.gitignore` suggestions), and multi-commit ordering.

---

## Reference Files Quick Index

| File | What It Contains |
|---|---|
| `refs/commit-types.md` | All 12 commit types with definitions, examples, and a decision flowchart |
| `refs/examples.md` | Real-world examples: Node.js, React, Django, Go, monorepo, full end-to-end sessions |
| `refs/diff-analysis.md` | Git diff commands, hunk reading, type inference rules, common traps |
| `refs/scope-detection.md` | Nested path parsing, project-type maps, ambiguous file strategies |
| `refs/commit-ordering.md` | Dependency-based ordering, tier system, worked examples |
| `refs/body-writing-guide.md` | Before/after template, prose rules, footer structure, anti-patterns |
| `refs/memory-schema.md` | Session memory keys, lifecycle, natural language inference table |
| `refs/checklist.md` | Pre-commit checklist, security red flags, .gitignore suggestions |
