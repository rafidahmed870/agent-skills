# Pre-Commit Checklist

Run through this checklist mentally before executing any `git commit`. It takes ten seconds and prevents the most common mistakes.

---

## Before You Stage Anything

- [ ] **Git is initialized.** `git status` returned a valid repository state, not "not a git repository."
- [ ] **No merge conflicts are present.** `git status` does not show any files with conflict markers (`UU`, `AA`, `DD`).
- [ ] **Not in detached HEAD state.** If detached HEAD, warned the user and waited for their decision.
- [ ] **There are actual changes to commit.** The working tree is not clean.

---

## File Staging

- [ ] **Correct files are staged** for each commit group. No accidental extras.
- [ ] **If `existing_only` mode is active:** Only tracked/modified files are staged. No untracked files have been added.
- [ ] **If a user-specified file list was given:** Only those files are staged, nothing else.
- [ ] **No sensitive files are being committed.** Check for: `.env`, `*.pem`, `*.key`, `*secret*`, `*password*`, `credentials.*`. If found, alert the user immediately and do not stage them.

---

## Commit Message Quality

- [ ] **Type is correct.** It matches the actual nature of the change (not just the most common type).
- [ ] **Scope is appropriate.** It reflects the logical domain, not the file path or folder name.
- [ ] **Description is in imperative mood.** "add", "fix", "remove" — not "added", "fixing", "removed".
- [ ] **Description is lowercase** after the colon.
- [ ] **Description is under 72 characters.**
- [ ] **Description says what changed and implies why** — not just which file was touched.
- [ ] **No period at the end of the description line.**

---

## Breaking Changes

- [ ] **If this is a breaking change:** The `!` suffix is present on the type (e.g., `feat!`) OR a `BREAKING CHANGE:` footer is included.
- [ ] **The breaking change footer explains** what broke and what consumers should do instead.
- [ ] **User has been explicitly informed** that this commit will trigger a major version bump.

---

## Multi-Commit Sessions

- [ ] **Each commit is atomic** — it represents one logical unit of change.
- [ ] **No commit mixes unrelated changes.** A `feat` for a new endpoint and a `fix` for an unrelated bug should be separate commits.
- [ ] **Commit order is logical** — foundational changes (schema, config) come before the features that depend on them.

---

## Preview (Unless Skipped)

- [ ] **The full commit plan was shown to the user** — including type, scope, description, and which files each commit covers.
- [ ] **User confirmed** (or `skip_preview` is `true` in session memory).
- [ ] **Any user-requested adjustments** to messages or groupings have been applied.

---

## Post-Commit

- [ ] **A summary was shown** listing every commit that was created.
- [ ] **Any failures were reported** clearly — which commit failed and what git said.
- [ ] **Session memory was updated** with scopes used, mode, and preferences for this session.

---

## Security Red Flags — Stop and Alert Immediately

If any of the following are detected in the files being staged, **stop, do not commit, and alert the user:**

| Pattern | Why It's Dangerous |
|---|---|
| `.env`, `.env.local`, `.env.production` | May contain API keys, database passwords |
| `*.pem`, `*.key`, `*.p12`, `*.pfx`, `*.crt` | Private keys and certificates |
| Files matching `*secret*`, `*password*`, `*credential*` | Likely contain sensitive values |
| Hardcoded strings matching `sk_live_`, `pk_live_`, `sk_test_` | Stripe API keys |
| Hardcoded strings matching `AKIA[0-9A-Z]{16}` | AWS access key IDs |
| `id_rsa`, `id_ed25519`, `id_ecdsa` without `.pub` extension | SSH private keys |
| `.htpasswd` | Apache password file |
| `*.keystore`, `*.jks` | Java/Android keystores |
| `google-services.json`, `GoogleService-Info.plist` | Firebase credentials |
| `serviceAccountKey.json` | Google Cloud service account |

Alert text:
> "⚠️ I noticed `<filename>` is about to be staged. This file may contain sensitive credentials. I've stopped before staging anything. Please verify this file should be committed, or add it to `.gitignore` first."

---

## .gitignore Suggestions After a Security Flag

When a security flag is triggered, **always offer to add the file to `.gitignore`** as part of the alert. Do not add it silently — ask first.

### Suggested alert with .gitignore offer:

```
⚠️ Security flag: `.env` is about to be staged. This file likely contains
secrets that should never be committed.

I've paused before staging anything.

Options:
  A) Add `.env` to .gitignore and continue committing the other files.
  B) Add `.env` to .gitignore and also create a `.env.example` with
     placeholder values as a safe reference for other developers.
  C) Skip `.env` for this commit but don't add it to .gitignore yet.
  D) Cancel everything — I'll handle this manually.

What would you like to do?
```

### .gitignore entries to suggest by file type:

| Flagged File | Suggested .gitignore Entry |
|---|---|
| `.env`, `.env.local`, `.env.*` | `.env` / `.env.*` / `.env.local` |
| `*.pem`, `*.key` | `*.pem` / `*.key` / `*.p12` / `*.pfx` |
| `id_rsa`, `id_ed25519` | `id_rsa` / `id_ed25519` / `id_ecdsa` |
| `google-services.json` | `google-services.json` |
| `serviceAccountKey.json` | `serviceAccountKey.json` / `*serviceAccount*.json` |
| `*.keystore`, `*.jks` | `*.keystore` / `*.jks` |

### .env.example template to offer:

When the user chooses option B above, generate a `.env.example` by reading the `.env` file and replacing all values with descriptive placeholders:

```bash
# Original .env
DATABASE_URL=postgresql://admin:s3cr3t@localhost:5432/mydb
STRIPE_SECRET_KEY=sk_live_abc123...
JWT_SECRET=my-super-secret-key

# Generated .env.example
DATABASE_URL=postgresql://<user>:<password>@<host>:<port>/<database>
STRIPE_SECRET_KEY=sk_live_<your_stripe_secret_key>
JWT_SECRET=<your_jwt_secret_min_32_chars>
```

Commit the `.env.example` with:
```
chore: add .env.example with placeholder values for local setup
```

---

## Quick Sanity Questions

Before hitting commit, ask yourself:

1. **If someone reads only this commit message in `git log --oneline`, will they understand what changed?**
2. **If this commit is reverted six months from now, is it clear what will be undone?**
3. **Is every file in this commit related to the same change?** If not, split it.
4. **Would a junior engineer reading this history learn something useful about why decisions were made?**

If the answer to any of these is "no", revise the message or the grouping before committing.
