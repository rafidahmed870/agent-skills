# Examples & Anti-Patterns

Real-world before-and-after examples demonstrating the four core principles of the `implemention` skill.

---

## 1. Think Before Coding

### Example 1: Hidden Assumptions

**User Request:** "Add a feature to export user data"

**Bad (Wrong Assumptions):**

```python
def export_users(format='json'):
    """Export all users to a file."""
    users = User.query.all()

    if format == 'json':
        with open('users.json', 'w') as f:
            json.dump([u.to_dict() for u in users], f)
    elif format == 'csv':
        with open('users.csv', 'w') as f:
            writer = csv.DictWriter(f, fieldnames=['id', 'email', 'name'])
            writer.writeheader()
            writer.writerows([u.to_dict() for u in users])

    return f"Exported {len(users)} users"
```

_Problems:_ Assumed exporting all users without pagination/privacy checks, assumed file paths, assumed fields, and assumed CSV columns without checking the actual schema.

**Good (Surface Assumptions):**

```text
Before implementing, I need to clarify:

1. Scope: Export all users or a filtered subset? (privacy implications)
2. Format: Did "export" mean:
   - Download file in browser?
   - Background job with email notification?
   - API endpoint returning data?
3. Fields: Which user fields should be included? (some may be sensitive)
4. Volume: How many users typically? (affects pagination/streaming)

Simplest approach: Add an API endpoint that returns paginated JSON.
What's your preference?
```

### Example 2: Multiple Interpretations

**User Request:** "Make the search faster"

**Bad (Pick Silently):**

```python
# Adds caching, database indexes, and async processing
# without asking which kind of "faster" matters
@lru_cache(maxsize=1000)
async def search(query: str) -> List[Result]:
    # ... 200 lines of optimization code
```

**Good (Present Interpretations & Tradeoffs):**

```text
"Make the search faster" could mean:

1. Faster response time (< 100ms instead of 500ms)
   - Add database indexes, cache frequent queries
2. Higher concurrent throughput
   - Add async/await, connection pooling
3. Faster perceived speed (UX)
   - Show partial results immediately, progressive loading

Current search takes ~500ms for typical queries.
Which aspect matters most for your use case?
```

---

## 2. Simplicity First

### Example 1: Over-Abstraction

**User Request:** "Add a function to calculate discount"

**Bad (Overengineered):**

```python
from abc import ABC, abstractmethod
from dataclasses import dataclass

class DiscountStrategy(ABC):
    @abstractmethod
    def calculate(self, amount: float) -> float:
        pass

class PercentageDiscount(DiscountStrategy):
    def __init__(self, percentage: float):
        self.percentage = percentage

    def calculate(self, amount: float) -> float:
        return amount * (self.percentage / 100)

class FixedDiscount(DiscountStrategy):
    def __init__(self, fixed_amount: float):
        self.fixed_amount = fixed_amount

    def calculate(self, amount: float) -> float:
        return min(self.fixed_amount, amount)

@dataclass
class DiscountConfig:
    strategy: DiscountStrategy
    min_purchase: float = 0.0
    max_discount: float = float('inf')

class DiscountCalculator:
    def __init__(self, config: DiscountConfig):
        self.config = config

    def apply_discount(self, amount: float) -> float:
        if amount < self.config.min_purchase:
            return 0
        discount = self.config.strategy.calculate(amount)
        return min(discount, self.config.max_discount)
```

**Good (Simple):**

```python
def calculate_discount(amount: float, percent: float) -> float:
    """Calculate discount amount. percent should be 0-100."""
    return amount * (percent / 100)
```

_When to add complexity:_ Only when multiple discount types are actually needed. Refactor then.

### Example 2: Speculative Features

**User Request:** "Save user preferences to database"

**Bad (Unnecessary Features):**

```python
class PreferenceManager:
    def __init__(self, db, cache=None, validator=None):
        self.db = db
        self.cache = cache or InMemoryCache()
        self.validator = validator or DefaultValidator()

    def save(self, user_id: int, prefs: dict,
             merge: bool = True,
             validate: bool = True,
             notify: bool = False) -> bool:
        if validate:
            errors = self.validator.validate(prefs)
            if errors:
                raise ValidationError(errors)

        existing = self.get(user_id) if merge else {}
        if merge:
            existing.update(prefs)
            prefs = existing

        self.db.execute(
            "UPDATE users SET preferences = ? WHERE id = ?",
            (json.dumps(prefs), user_id)
        )

        if self.cache:
            self.cache.set(f"prefs:{user_id}", prefs)

        if notify:
            self.notify_preference_change(user_id, prefs)

        return True
```

**Good (Just What Was Asked):**

```python
def save_preferences(db, user_id: int, preferences: dict):
    """Save user preferences to database."""
    db.execute(
        "UPDATE users SET preferences = ? WHERE id = ?",
        (json.dumps(preferences), user_id)
    )
```

---

## 3. Surgical Changes

### Example 1: Drive-by Refactoring

**User Request:** "Fix the bug where empty emails crash the validator"

**Bad (Too Much):**

```diff
  def validate_user(user_data):
-     # Check email format
-     if not user_data.get('email'):
+     """Validate user data."""
+     email = user_data.get('email', '').strip()
+
+     # Validate email
+     if not email:
          raise ValueError("Email required")
-
-     # Basic email validation
-     if '@' not in user_data['email']:
+     if '@' not in email or '.' not in email.split('@')[1]:
          raise ValueError("Invalid email")
-
-     # Check username
-     if not user_data.get('username'):
+     # Validate username
+     username = user_data.get('username', '').strip()
+     if not username:
          raise ValueError("Username required")
+     if len(username) < 3:
+         raise ValueError("Username too short")
+     if not username.isalnum():
+         raise ValueError("Username must be alphanumeric")

      return True
```

**Good (Surgical):**

```diff
  def validate_user(user_data):
      # Check email format
-     if not user_data.get('email'):
+     email = user_data.get('email', '')
+     if not email or not email.strip():
          raise ValueError("Email required")

      # Basic email validation
-     if '@' not in user_data['email']:
+     if '@' not in email:
          raise ValueError("Invalid email")

      # Check username
      if not user_data.get('username'):
          raise ValueError("Username required")

      return True
```

### Example 2: Style Drift

**User Request:** "Add logging to the upload function"

**Bad (Reformats Everything):** Changes quote style (`'` to `"`), adds unrequested type hints and docstrings, reformats whitespace, and rewrites boolean return logic.

**Good (Match Existing Style):**

```diff
+ import logging
+
+ logger = logging.getLogger(__name__)
+
  def upload_file(file_path, destination):
+     logger.info(f'Starting upload: {file_path}')
      try:
          with open(file_path, 'rb') as f:
              data = f.read()

          response = requests.post(destination, files={'file': data})

          if response.status_code == 200:
+             logger.info(f'Upload successful: {file_path}')
              return True
          else:
+             logger.error(f'Upload failed: {file_path}, status={response.status_code}')
              return False
      except Exception as e:
-         print(f"Error: {e}")
+         logger.exception(f'Upload error: {file_path}')
          return False
```

---

## 4. Goal-Driven Execution

### Example 1: Vague vs. Verifiable

**User Request:** "Fix the authentication system"

**Bad (Vague):** "1. Review code, 2. Identify issues, 3. Make improvements, 4. Test changes."

**Good (Verifiable):**

```text
If the specific issue is "users stay logged in after password change":

1. Write test: Change password -> verify old session invalidated
   Verify: Test fails (reproduces bug)
2. Implement: Invalidate sessions on password change
   Verify: Test passes
3. Check edge cases: Multiple active sessions, concurrent changes
   Verify: Additional tests pass
4. Verify no regression: Existing auth tests still pass
   Verify: Full test suite green
```

### Example 2: Multi-Step with Verification

**User Request:** "Add rate limiting to the API"

**Bad (All at Once):** Implements Redis backend, multiple strategies, config system, and monitoring in one 300-line commit with no incremental verification.

**Good (Incremental with Verification):**

```text
1. Add basic in-memory rate limiting (single endpoint)
   Verify: Test 100 requests -> first 10 succeed, rest get 429
2. Extract to middleware (apply to all endpoints)
   Verify: Rate limits apply across endpoints; existing tests pass
3. Add Redis backend (for multi-server)
   Verify: Rate limit persists across restarts and shared instances
4. Add per-endpoint configuration
   Verify: /search allows 10/min, /users allows 100/min
```

### Example 3: Test-First Verification

**User Request:** "The sorting breaks when there are duplicate scores"

**Good (Reproduce First, Then Fix):**

```python
# 1. Write a test that reproduces the issue
def test_sort_with_duplicate_scores():
    scores = [
        {'name': 'Alice', 'score': 100},
        {'name': 'Bob', 'score': 100},
        {'name': 'Charlie', 'score': 90},
    ]
    result = sort_scores(scores)
    assert [r['name'] for r in result] == ['Alice', 'Bob', 'Charlie']

# Verify: Fails before the fix

# 2. Fix with deterministic tie-breaking
def sort_scores(scores):
    """Sort by score descending, then name ascending for ties."""
    return sorted(scores, key=lambda x: (-x['score'], x['name']))

# Verify: Test passes consistently
```

---

## Anti-Patterns Summary

| Principle               | Anti-Pattern                                            | Fix                                                             |
| :---------------------- | :------------------------------------------------------ | :-------------------------------------------------------------- |
| **Think Before Coding** | Silently assumes format, fields, or scope               | List assumptions explicitly and ask for clarification           |
| **Simplicity First**    | Strategy pattern for a single discount calculation      | One simple function until complexity is actually needed         |
| **Surgical Changes**    | Reformats quotes and adds type hints while fixing a bug | Change only lines that directly address the request             |
| **Goal-Driven**         | "I'll review and improve the code"                      | "Write test for bug X -> make it pass -> verify no regressions" |

## Key Insight

Overcomplicated code often follows real design patterns — the problem is **timing**. Premature complexity makes code harder to read, test, and maintain.

**Good code solves today's problem simply, not tomorrow's problem prematurely.**
