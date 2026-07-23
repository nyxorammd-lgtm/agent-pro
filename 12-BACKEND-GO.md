# 12-BACKEND-GO.md

## Go Backend Engineering — Strict Rules

---

## Purpose

Define strict Go coding rules for the NYXORA project. Go is unforgiving — these rules prevent the most common mistakes.

## Scope

All Go code in backend services.

## Absolute Rules (Never Break These)

```
Rule 1: NEVER ignore errors with _
  ❌ NEVER DO THIS:
  result, _ := doSomething()  // ERROR IGNORED — bugs hide here

  ✅ ALWAYS DO THIS:
  result, err := doSomething()
  if err != nil {
      return fmt.Errorf("doSomething failed: %w", err)
  }
  WHY: Ignored errors cause silent failures that are impossible to debug in production

Rule 2: ALWAYS use context.WithTimeout for network operations
  ❌ NEVER DO THIS:
  resp, err := http.Get(url)  // No timeout — hangs forever

  ✅ ALWAYS DO THIS:
  ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
  defer cancel()
  req, err := http.NewRequestWithContext(ctx, "GET", url, nil)
  WHY: Without timeout, one slow server kills your entire application

Rule 3: NEVER use panic() for error handling
  ❌ NEVER DO THIS:
  if user == nil {
      panic("user not found")  // Crashes entire application

  ✅ ALWAYS DO THIS:
  if user == nil {
      return nil, fmt.Errorf("user not found: %s", userID)
  }
  WHY: Panic crashes the entire process. Return errors instead.

Rule 4: ALWAYS close resources with defer
  ❌ NEVER DO THIS:
  file, _ := os.Open("data.txt")
  data, _ := io.ReadAll(file)
  // File never closed — resource leak

  ✅ ALWAYS DO THIS:
  file, err := os.Open("data.txt")
  if err != nil {
      return err
  }
  defer file.Close()
  data, err := io.ReadAll(file)
  WHY: Unclosed resources cause memory leaks and file descriptor exhaustion

Rule 5: NEVER use == for error comparison
  ❌ NEVER DO THIS:
  if err == sql.ErrNoRows {  // May miss wrapped errors

  ✅ ALWAYS DO THIS:
  if errors.Is(err, sql.ErrNoRows) {
  WHY: errors.Is handles error wrapping, == does not

Rule 6: ALWAYS use structured logging
  ❌ NEVER DO THIS:
  log.Printf("User %s created", userID)  // Unstructured, hard to search

  ✅ ALWAYS DO THIS:
  slog.Info("user created", "user_id", userID, "email", email)
  WHY: Structured logs can be queried, filtered, and analyzed
```

## Code Style Rules

```go
// Rule 7: Keep functions short (max 30 lines)
❌ NEVER:
func processOrder(order Order) error {
    // 200 lines of code in one function
}

✅ ALWAYS:
func processOrder(order Order) error {
    if err := validateOrder(order); err != nil {
        return fmt.Errorf("validate: %w", err)
    }
    if err := saveOrder(order); err != nil {
        return fmt.Errorf("save: %w", err)
    }
    return notifyUser(order.UserID)
}

// Rule 8: Use early returns (no deep nesting)
❌ NEVER:
func getUser(id string) (*User, error) {
    if id != "" {
        user, err := db.FindByID(id)
        if err == nil {
            return user, nil
        } else {
            return nil, err
        }
    } else {
        return nil, fmt.Errorf("empty id")
    }
}

✅ ALWAYS:
func getUser(id string) (*User, error) {
    if id == "" {
        return nil, fmt.Errorf("empty id")
    }
    user, err := db.FindByID(id)
    if err != nil {
        return nil, fmt.Errorf("find user: %w", err)
    }
    return user, nil
}
```

## Error Handling Rules

```go
// Rule 9: Always wrap errors with context
❌ NEVER:
return err  // No context — impossible to trace

✅ ALWAYS:
return fmt.Errorf("create user: %w", err)
WHY: Wrapped errors show the call chain when debugging

// Rule 10: Use custom error types for business logic
type NotFoundError struct {
    Resource string
    ID       string
}

func (e *NotFoundError) Error() string {
    return fmt.Sprintf("%s not found: %s", e.Resource, e.ID)
}

// Usage:
if user == nil {
    return &NotFoundError{Resource: "user", ID: userID}
}
WHY: Custom errors enable proper error handling in callers
```

## Concurrency Rules

```go
// Rule 11: Always use context for cancellation
❌ NEVER:
func worker(jobs <-chan Job) {
    for job := range jobs {
        process(job)  // No way to cancel
    }
}

✅ ALWAYS:
func worker(ctx context.Context, jobs <-chan Job) {
    for {
        select {
        case <-ctx.Done():
            return  // Graceful shutdown
        case job := <-jobs:
            process(job)
        }
    }
}

// Rule 12: Never use goroutines without WaitGroup
❌ NEVER:
go doSomething()  // May not finish before program exits

✅ ALWAYS:
var wg sync.WaitGroup
wg.Add(1)
go func() {
    defer wg.Done()
    doSomething()
}()
wg.Wait()
WHY: Goroutines without WaitGroup cause race conditions
```

## Testing Rules

```go
// Rule 13: Table-driven tests for multiple cases
❌ NEVER:
func TestAdd(t *testing.T) {
    result := Add(1, 2)
    if result != 3 {
        t.Error("failed")
    }
    // What about Add(0, 0)? Add(-1, 1)? Add(MAX_INT, 1)?
}

✅ ALWAYS:
func TestAdd(t *testing.T) {
    tests := []struct {
        name     string
        a, b     int
        expected int
    }{
        {"positive", 1, 2, 3},
        {"zero", 0, 0, 0},
        {"negative", -1, 1, 0},
    }
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            result := Add(tt.a, tt.b)
            if result != tt.expected {
                t.Errorf("Add(%d, %d) = %d, want %d", tt.a, tt.b, result, tt.expected)
            }
        })
    }
}
WHY: Table-driven tests catch edge cases automatically
```

## Project Structure

```
project/
├── cmd/
│   └── server/
│       └── main.go          # Entry point only
├── internal/
│   ├── handler/             # HTTP handlers
│   │   ├── user.go
│   │   └── user_test.go
│   ├── service/             # Business logic
│   │   ├── user.go
│   │   └── user_test.go
│   ├── repository/          # Data access
│   │   ├── user.go
│   │   └── user_test.go
│   └── model/               # Data models
│       └── user.go
├── pkg/                     # Shared packages
│   ├── validator/
│   └── logger/
├── go.mod
└── go.sum
```

## Common Mistakes

| Mistake | Why It's Bad | Fix |
|---------|--------------|-----|
| `_ = err` | Hides bugs | Always handle errors |
| `go func()` | Race conditions | Use WaitGroup |
| No context | Can't cancel | Always use context |
| Deep nesting | Hard to read | Early returns |
| `panic()` | Crashes app | Return errors |
| No defer | Resource leaks | Always defer Close |
| `== err` | Misses wraps | Use errors.Is |
| Printf logging | Hard to search | Use slog |

## References

- Effective Go
- Go Code Review Comments
- Go Proverbs
- 100 Go Mistakes
