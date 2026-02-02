# Phase 5: Implementation

**Goal**: Implement the code to make all tests pass, following the approved plan.

## When to Use

After [Test Creation](04-test-creation.md) is reviewed and approved by the user.

## Inputs Required

- Approved implementation plan (Phase 3)
- Approved test suite (Phase 4)
- All tests currently failing

## Process

### Step 1: Verify Starting State

Before writing any implementation code:

```bash
# Run tests - should fail
go test ./internal/feature/... -v

# Verify the failure is "not implemented" not "test broken"
# Expected: undefined: NewFeatureService
# NOT: panic, nil pointer, etc.
```

### Step 2: Implement in Order

Follow the implementation sequence from the plan. For each step:

1. **Implement the minimum code to compile**
   - Define types, interfaces, function signatures
   - Return zero values or stub implementations

2. **Run tests**
   - Tests should now compile but fail assertions
   - This verifies test-to-code wiring is correct

3. **Implement to pass tests**
   - Write actual logic
   - Run tests after each significant change

4. **Refactor if needed**
   - Once tests pass, improve code quality
   - Tests ensure refactoring doesn't break functionality

### Step 3: TDD Cycle Per Function

For each function/method:

```
┌──────────────────────────────────────────────┐
│  RED: Tests fail                             │
│  ↓                                           │
│  GREEN: Minimal code to pass                 │
│  ↓                                           │
│  REFACTOR: Improve without breaking tests   │
│  ↓                                           │
│  (repeat for next function)                  │
└──────────────────────────────────────────────┘
```

### Step 4: Handle Compilation First

Start with types and interfaces to make tests compile:

```go
// Step 1: Define types (tests compile, assertions fail)
type RateLimiter interface {
    Check(ctx context.Context, key string) (Result, error)
}

type Result struct {
    Allowed   bool
    Remaining int
    ResetAt   time.Time
}

// Stub implementation
type redisLimiter struct{}

func NewRateLimiter(cfg Config, client RedisClient) RateLimiter {
    return &redisLimiter{}
}

func (r *redisLimiter) Check(ctx context.Context, key string) (Result, error) {
    // TODO: implement
    return Result{}, nil
}
```

### Step 5: Implement Logic

Now implement the actual logic:

```go
func (r *redisLimiter) Check(ctx context.Context, key string) (Result, error) {
    // Actual implementation
    count, err := r.client.IncrBy(ctx, key, 1)
    if err != nil {
        return Result{}, fmt.Errorf("redis incr: %w", err)
    }

    if count == 1 {
        // First request in window, set expiry
        r.client.Expire(ctx, key, r.config.Window)
    }

    allowed := count <= int64(r.config.Limit)
    remaining := r.config.Limit - int(count)
    if remaining < 0 {
        remaining = 0
    }

    return Result{
        Allowed:   allowed,
        Remaining: remaining,
        ResetAt:   time.Now().Add(r.config.Window),
    }, nil
}
```

### Step 6: Run Tests Continuously

After each change:

```bash
# Run specific test
go test ./internal/ratelimit/... -v -run TestRateLimiter_Check

# Run all tests
go test ./internal/ratelimit/... -v

# Run with race detector
go test ./internal/ratelimit/... -race

# Run with coverage
go test ./internal/ratelimit/... -coverprofile=coverage.out
go tool cover -html=coverage.out
```

### Step 7: Integration Tests

Once unit tests pass, run integration tests:

```bash
# Run integration tests (requires test infrastructure)
go test ./internal/ratelimit/... -v -tags=integration
```

### Step 8: Benchmark Tests

If performance is a requirement:

```bash
# Run benchmarks
go test ./internal/ratelimit/... -bench=. -benchmem

# Compare with baseline
go test ./internal/ratelimit/... -bench=. -benchmem > new.txt
benchcmp old.txt new.txt
```

## Output

### Implementation Complete Checklist

```markdown
## Implementation Complete: [ISSUE_ID]

### Test Results
- [ ] All unit tests pass
- [ ] All integration tests pass
- [ ] Benchmarks meet requirements
- [ ] Race detector finds no issues

### Coverage
- Package coverage: X%
- Critical paths covered: Yes/No

### Code Quality
- [ ] Follows existing codebase patterns
- [ ] No new linter warnings
- [ ] Error handling complete
- [ ] Logging/metrics added per requirements

### Files Changed
| File | Lines Added | Lines Removed |
|------|-------------|---------------|
| limiter.go | 150 | 0 |
| middleware.go | 80 | 0 |
| router.go | 5 | 0 |

### Ready for Final Review: Yes
```

## Go Implementation Best Practices

### Error Handling
```go
// Wrap errors with context
if err != nil {
    return fmt.Errorf("failed to check rate limit for %s: %w", key, err)
}

// Define package errors
var (
    ErrRateLimited = errors.New("rate limit exceeded")
    ErrRedisUnavailable = errors.New("redis unavailable")
)

// Return typed errors for callers
if count > limit {
    return Result{}, ErrRateLimited
}
```

### Interface Design
```go
// Keep interfaces small
type RateLimiter interface {
    Check(ctx context.Context, key string) (Result, error)
}

// Accept interfaces, return structs
func NewMiddleware(limiter RateLimiter) *Middleware {
    return &Middleware{limiter: limiter}
}
```

### Configuration
```go
// Use functional options for complex config
type Option func(*limiterConfig)

func WithLimit(limit int) Option {
    return func(c *limiterConfig) {
        c.limit = limit
    }
}

func NewRateLimiter(opts ...Option) *RateLimiter {
    cfg := defaultConfig()
    for _, opt := range opts {
        opt(&cfg)
    }
    return &RateLimiter{config: cfg}
}
```

### Context Usage
```go
// Always accept context as first parameter
func (r *RateLimiter) Check(ctx context.Context, key string) (Result, error) {
    // Respect context cancellation
    select {
    case <-ctx.Done():
        return Result{}, ctx.Err()
    default:
    }

    // Pass context to downstream calls
    count, err := r.client.IncrBy(ctx, key, 1)
    ...
}
```

### Concurrency Safety
```go
// Document thread safety
// RateLimiter is safe for concurrent use.
type RateLimiter struct {
    mu     sync.RWMutex
    config Config
    client RedisClient
}

// Use appropriate locking
func (r *RateLimiter) UpdateConfig(cfg Config) {
    r.mu.Lock()
    defer r.mu.Unlock()
    r.config = cfg
}

func (r *RateLimiter) Check(ctx context.Context, key string) (Result, error) {
    r.mu.RLock()
    limit := r.config.Limit
    r.mu.RUnlock()
    ...
}
```

## Debugging Failing Tests

### Test Output Analysis
```bash
# Verbose output
go test -v ./... 2>&1 | tee test.log

# Run single test with extra output
go test -v -run TestSpecificCase ./...
```

### Common Issues

**1. Test Isolation**
```go
// Bad: Shared state between tests
var globalCounter int

// Good: Fresh state per test
func TestFeature(t *testing.T) {
    counter := 0  // Local to test
    ...
}
```

**2. Time-Dependent Tests**
```go
// Bad: Real time
time.Sleep(time.Second)

// Good: Injectable clock
type Clock interface {
    Now() time.Time
}

type mockClock struct {
    now time.Time
}

func (m *mockClock) Now() time.Time { return m.now }
func (m *mockClock) Advance(d time.Duration) { m.now = m.now.Add(d) }
```

**3. Flaky Tests**
```go
// Bad: Race condition in test
go doThing()
assert(thingDone)  // Might not be done yet

// Good: Synchronization
done := make(chan struct{})
go func() {
    doThing()
    close(done)
}()
<-done
assert(thingDone)
```

## Final Verification

Before marking implementation complete:

```bash
# Full test suite
go test ./... -race -cover

# Linting
golangci-lint run ./...

# Build check
go build ./...

# Integration tests (if applicable)
go test ./... -tags=integration

# Benchmark comparison (if applicable)
go test ./... -bench=. -benchmem
```

## Checklist Before Final Review

- [ ] All unit tests pass
- [ ] All integration tests pass
- [ ] Race detector clean
- [ ] Coverage meets target
- [ ] Code follows project patterns
- [ ] Linter passes
- [ ] Error handling complete
- [ ] Logging/observability added
- [ ] Documentation updated (if public API)

## Post-Implementation

After the code is reviewed and approved:

1. **Update Linear issue** - Move to "Done" or next status
2. **Clean up** - Remove any temporary debug code
3. **Document** - Update relevant documentation if needed
4. **Notify** - Let stakeholders know the task is complete
