# Diff Analysis Guide

Reading a diff is the most important skill in this entire workflow. The commit type, scope, description, and body all flow from understanding *what actually changed* — not just which files were touched, but what the code is doing differently and why that matters. This guide teaches you how to read diffs deliberately.

---

## The Commands to Run

Always run these in order. Each gives you a different lens on the same changes.

### 1. Get the file list first
```bash
git status --short
```
Output legend:
```
M  src/auth/token.ts        # Modified, staged
 M src/api/users.ts         # Modified, unstaged
A  src/db/migrations/005.sql # New file, staged
D  src/legacy/oldAuth.js    # Deleted
?? src/utils/newHelper.ts   # Untracked (new, not staged)
R  src/old.ts -> src/new.ts # Renamed
```

### 2. Read the unstaged diff
```bash
git diff
```
Shows changes in tracked files that haven't been staged yet.

### 3. Read the staged diff
```bash
git diff --cached
```
Shows changes that are already staged (what will go into the next commit).

### 4. Read a specific file's diff
```bash
git diff -- src/auth/token.ts
git diff HEAD -- src/auth/token.ts   # Compare to last commit
```

### 5. Read a new (untracked) file
New files don't appear in `git diff`. Use:
```bash
git diff --no-index /dev/null src/utils/newHelper.ts
```
Or simply read the file content directly — it's all new.

### 6. Stat summary for large changesets
```bash
git diff --stat
git diff --stat HEAD
```
Output:
```
src/auth/token.ts       | 42 ++++++++++++++++++----
src/api/users.ts        |  8 ++--
src/db/migrations/005.sql | 15 ++++++
3 files changed, 57 insertions(+), 8 deletions(-)
```
Use this to understand the *weight* of each file's changes before diving into the full diff.

---

## How to Read a Diff Hunk

A diff hunk looks like this:

```diff
@@ -23,7 +23,12 @@ export class TokenService {
   private readonly secret: string;
 
-  generateToken(userId: string): string {
-    return jwt.sign({ sub: userId }, this.secret, { expiresIn: '1h' });
+  generateToken(userId: string, options?: TokenOptions): string {
+    const expiresIn = options?.expiresIn ?? this.defaultExpiry;
+    const payload = { sub: userId, iat: Date.now() };
+    return jwt.sign(payload, this.secret, {
+      expiresIn,
+      algorithm: options?.algorithm ?? 'HS256',
+    });
   }
```

Breaking it down:
- `@@ -23,7 +23,12 @@` — the hunk header. `-23,7` means the old file starts at line 23, 7 lines shown. `+23,12` means the new file starts at line 23, 12 lines shown.
- Lines starting with `-` — removed in the new version
- Lines starting with `+` — added in the new version
- Lines with no prefix — unchanged context lines

**What this diff tells you:**
- The function signature changed (added `options` parameter) → potential breaking change if callers don't handle the new signature
- The behavior changed (dynamic expiry, algorithm option) → this is `feat`, not `refactor`
- The core logic is preserved, just extended → not a rewrite

---

## Type Inference Rules from Diff Content

Read the diff content — not just the filename — and apply these rules.

### Signs this is `feat`
- A new function, method, class, or module is added
- An existing function gains new parameters or return values
- A new API endpoint, CLI flag, or config option appears
- New UI component or screen added
- Existing behavior is extended (more options, more formats supported)

```diff
+  async exportToCsv(filters: ExportFilters): Promise<Buffer> {
+    const rows = await this.fetchFiltered(filters);
+    return this.csvBuilder.build(rows);
+  }
```
→ `feat`: new capability (CSV export) that didn't exist

---

### Signs this is `fix`
- A condition is added to handle a case that was previously unhandled
- An off-by-one error, null check, or type coercion is corrected
- Error handling is added where there was none
- A wrong value, wrong status code, or wrong logic is replaced
- A race condition or timing issue is resolved

```diff
-  return user.address.city;
+  return user.address?.city ?? 'Unknown';
```
→ `fix`: null safety added to prevent crash on missing address

```diff
-  res.status(500).json({ error: 'Not found' });
+  res.status(404).json({ error: 'User not found' });
```
→ `fix`: wrong HTTP status code corrected

---

### Signs this is `refactor`
- Logic is reorganized but the inputs and outputs are identical
- Code is extracted into helper functions or separate files
- Variables or functions are renamed for clarity
- Duplication is removed via abstraction
- A class is split into smaller classes

```diff
-  // inline validation logic (30 lines)
+  const errors = validateUserInput(input);  // extracted to validateUserInput()
```
→ `refactor`: same validation, now in its own function

**Key test:** If you removed this change, would any test fail? If no test would fail (behavior unchanged), it's `refactor`.

---

### Signs this is `perf`
- An index is added to a database query
- Caching is introduced for an expensive operation
- A synchronous loop is replaced with a batch operation
- Lazy loading is added
- An N+1 query is resolved with a JOIN or eager load
- Memoization is added

```diff
+  @Memoize({ ttl: 300 })
   async getUserPermissions(userId: string): Promise<Permission[]> {
```
→ `perf`: memoization added, behavior unchanged

---

### Signs this is `style`
- Only whitespace, indentation, or line ending changes
- Quotes changed from single to double (or vice versa)
- Semicolons added/removed
- Trailing commas added/removed
- Import order rearranged
- Prettier or ESLint auto-fix applied

```diff
-const name='Alice'
+const name = 'Alice';
```
→ `style`: formatting only, no semantic change

**Warning:** If a "style" change also renames a variable or changes logic, it's not `style` anymore.

---

### Signs this is `docs`
- Only comments, JSDoc, TSDoc, or docstrings changed
- README or markdown files changed
- No `.ts`, `.js`, `.py`, `.go` logic changed
- Type annotations added for documentation purposes only (not for correctness)

```diff
-  // TODO: handle this
+  /**
+   * Validates the user's email format using RFC 5322 rules.
+   * @param email - The email string to validate
+   * @returns true if valid, false otherwise
+   */
```
→ `docs`: comment improved, no logic changed

---

### Signs this is `test`
- Files in `__tests__/`, `tests/`, `spec/`, or files matching `*.test.*`, `*.spec.*` changed
- `describe()`, `it()`, `test()`, `expect()` calls added or modified
- Test fixtures, mocks, or factories changed
- No production source files changed

```diff
+  it('returns 404 when user does not exist', async () => {
+    const res = await request(app).get('/users/nonexistent');
+    expect(res.status).toBe(404);
+  });
```
→ `test`: new test case, no production code changed

---

### Signs this is `schema`
- SQL `ALTER TABLE`, `CREATE TABLE`, `DROP COLUMN` statements
- ORM model fields added, removed, or renamed
- GraphQL schema type definitions changed
- Prisma/Sequelize/TypeORM model files changed
- Migration files added

```diff
+ALTER TABLE users ADD COLUMN email_verified BOOLEAN NOT NULL DEFAULT FALSE;
```
→ `schema`: database structure changed

```diff
+  emailVerified: {
+    type: DataTypes.BOOLEAN,
+    defaultValue: false,
+  },
```
→ `schema`: ORM model updated to reflect schema change

---

### Signs this is `build`
- `package.json`, `yarn.lock`, `package-lock.json` changed
- `tsconfig.json`, `webpack.config.js`, `vite.config.ts` changed
- `Makefile`, `CMakeLists.txt`, `Cargo.toml`, `requirements.txt`, `pyproject.toml` changed
- Dependency versions bumped

```diff
-  "react": "^18.2.0",
+  "react": "^18.3.0",
```
→ `build(deps)`: React version bumped

---

### Signs this is `ci`
- Files in `.github/workflows/`, `.gitlab-ci.yml`, `.circleci/`, `Jenkinsfile` changed
- Docker or docker-compose files for test environments changed
- Deployment scripts changed

```diff
+    - name: Cache node modules
+      uses: actions/cache@v3
+      with:
+        path: ~/.npm
+        key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
```
→ `ci`: GitHub Actions workflow updated

---

## Multi-File Diff Strategy

When many files change, don't try to read every hunk. Use this prioritization:

1. **Read the stat summary first** (`git diff --stat`) to understand which files have the most changes.
2. **Group files by directory** — files in the same folder usually belong to the same commit.
3. **Read the heaviest files** (most `+` lines) first. They usually determine the commit type.
4. **Scan lighter files** to confirm they're supporting changes (tests, docs, style) or a separate scope.
5. **Look for the "why"** — search for comments in the diff, TODO removals, or error handling additions that reveal the motivation.

---

## Detecting Breaking Changes from a Diff

Scan for these specific patterns. Any of them is a potential breaking change:

| Diff Pattern | What It Signals |
|---|---|
| Function signature: parameters removed or reordered | Callers may break |
| Function signature: required parameter added | All existing callers break |
| Return type changed (different shape, different type) | Consumers may break |
| `export` removed from a function/class/constant | Dependent code breaks |
| Environment variable renamed or removed | Deployments break |
| Database column renamed or dropped | Queries break |
| API endpoint path changed | Clients break |
| Config key renamed | All configs using old key break |
| Default behavior changed | Callers depending on old default break |

```diff
-export function getUser(id: string): User {
+export function getUser(id: string, includeDeleted?: boolean): User {
```
→ NOT breaking (optional parameter added, old callers still work)

```diff
-export function getUser(id: string): User {
+export function getUser(id: string, tenantId: string): User {
```
→ BREAKING (required parameter added, all existing callers break)

---

## When the Diff Is Too Large to Fully Read

If `git diff --stat` shows 50+ files or 1000+ line changes:

1. Use `git diff --stat` to identify the top 5 heaviest files.
2. Read only those files' full diffs.
3. For the remaining files, read only the hunk headers (`git diff --stat` + file names are usually enough).
4. Group files into clusters by directory or feature area.
5. If you're unsure about a file's intent, read just its first and last hunk — the first hunk often shows what was added, the last shows cleanup.
6. Tell the user: *"There are X files changed. I've grouped them into N commits. Let me know if any grouping seems off."*

---

## Common Diff Traps

**Trap 1: Reformatted file looks like a big change**
A Prettier run on a 500-line file produces hundreds of `+`/`-` lines but zero semantic changes. Check if lines were only reformatted — if the logic is identical, it's `style`, not `refactor`.

**Trap 2: Test file contains production logic**
Sometimes test files import and re-export utilities, or contain factory functions that production code uses. Read the import graph before assuming a test file change is `test`.

**Trap 3: Config change that changes behavior**
Changing a timeout value in a config file from `30000` to `5000` is not `chore` — it changes runtime behavior. It's closer to `fix` or `perf` depending on intent.

**Trap 4: Rename looks like delete + add**
`git status` shows a deleted file and a new file. Check if they're a rename: `git diff -M` detects renames. A rename is `refactor`, not `chore`.

**Trap 5: Generated files**
`package-lock.json`, `yarn.lock`, `*.generated.ts`, migration checksums — these change as a side effect of something else. Don't create a commit just for them. They belong in the same commit as the change that caused them (dependency update → `build`, schema change → `schema`).
