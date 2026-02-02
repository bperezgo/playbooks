# Phase 4: Test Creation (TDD)

**Goal**: Write all tests before implementation. Tests define the contract and serve as executable specifications.

## When to Use

After [Planning](03-planning.md) is approved. This is the first phase where code is written.

## Inputs Required

- Approved implementation plan
- Test specifications from acceptance criteria
- Examples of existing test patterns in codebase

## Process

### Step 1: Set Up Test Files

Create test file structure following Go conventions:

```
package_name/
├── feature.go         # (will be created in Phase 5)
└── feature_test.go    # Create this first
```

For integration tests, use build tags:
```go
//go:build integration

package feature_test
```

### Step 2: Write Test Stubs

Start with failing tests that define the interface:

```go
func TestFeature(t *testing.T) {
    // This will fail to compile - that's expected
    // It defines what we need to implement

    svc := NewFeatureService(config)
    result, err := svc.DoThing(input)

    // Assertions will be added next
}
```

### Step 3: Define Table-Driven Tests

Go's preferred testing pattern:

```go
func TestProcessRequest(t *testing.T) {
    tests := []struct {
        name    string
        input   Input
        want    Output
        wantErr error
    }{
        {
            name:  "valid input succeeds",
            input: Input{Value: "valid"},
            want:  Output{Result: "processed"},
        },
        {
            name:    "empty input returns validation error",
            input:   Input{Value: ""},
            wantErr: ErrInvalidInput,
        },
        {
            name:    "oversized input returns size error",
            input:   Input{Value: strings.Repeat("x", 10001)},
            wantErr: ErrInputTooLarge,
        },
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            got, err := ProcessRequest(tt.input)

            if tt.wantErr != nil {
                if !errors.Is(err, tt.wantErr) {
                    t.Errorf("error = %v, wantErr %v", err, tt.wantErr)
                }
                return
            }

            if err != nil {
                t.Fatalf("unexpected error: %v", err)
            }

            if !reflect.DeepEqual(got, tt.want) {
                t.Errorf("got = %v, want %v", got, tt.want)
            }
        })
    }
}
```

### Step 4: Create Mocks and Test Helpers

#### Generate Mocks (if using mockgen)
```bash
mockgen -source=internal/feature/interface.go -destination=internal/feature/mock_test.go
```

#### Or Write Manual Mocks
```go
type mockDependency struct {
    DoThingFunc func(ctx context.Context, id string) (Result, error)
}

func (m *mockDependency) DoThing(ctx context.Context, id string) (Result, error) {
    return m.DoThingFunc(ctx, id)
}
```

#### Test Helpers
```go
// newTestService creates a service with test dependencies
func newTestService(t *testing.T) *Service {
    t.Helper()
    return &Service{
        repo: &mockRepo{},
        cache: &mockCache{},
    }
}

// mustParseTime is a test helper for time parsing
func mustParseTime(t *testing.T, s string) time.Time {
    t.Helper()
    tm, err := time.Parse(time.RFC3339, s)
    if err != nil {
        t.Fatalf("failed to parse time %q: %v", s, err)
    }
    return tm
}
```

### Step 5: Write Integration Test Setup

```go
//go:build integration

package feature_test

import (
    "testing"
    "database/sql"
    _ "github.com/lib/pq"
)

var testDB *sql.DB

func TestMain(m *testing.M) {
    // Setup
    var err error
    testDB, err = sql.Open("postgres", os.Getenv("TEST_DATABASE_URL"))
    if err != nil {
        log.Fatal(err)
    }

    // Run tests
    code := m.Run()

    // Teardown
    testDB.Close()
    os.Exit(code)
}

func TestFeatureIntegration(t *testing.T) {
    // Clean state for this test
    t.Cleanup(func() {
        testDB.Exec("TRUNCATE features CASCADE")
    })

    // Test implementation
}
```

### Step 6: Write Benchmark Tests (if needed)

```go
func BenchmarkProcessRequest(b *testing.B) {
    svc := newBenchService()
    input := generateTestInput()

    b.ResetTimer()
    for i := 0; i < b.N; i++ {
        svc.ProcessRequest(input)
    }
}

func BenchmarkProcessRequestParallel(b *testing.B) {
    svc := newBenchService()
    input := generateTestInput()

    b.RunParallel(func(pb *testing.PB) {
        for pb.Next() {
            svc.ProcessRequest(input)
        }
    })
}
```

### Step 7: Verify Tests Fail Correctly

Run the tests - they should fail because the implementation doesn't exist:

```bash
go test ./internal/feature/... -v
```

Expected output:
```
# internal/feature
./feature_test.go:15:12: undefined: NewFeatureService
FAIL
```

This confirms tests are written correctly and awaiting implementation.

## Output

### Test Files Created
- [ ] `*_test.go` files for each package
- [ ] Mocks for dependencies
- [ ] Test helpers and fixtures
- [ ] Integration tests with build tags
- [ ] Benchmark tests (if applicable)

### Test Verification
```markdown
## Test Creation Complete: [ISSUE_ID]

### Unit Tests
| Test File | Test Count | Coverage Target |
|-----------|------------|-----------------|
| limiter_test.go | 8 | 90% |
| middleware_test.go | 5 | 85% |

### Integration Tests
| Test File | Test Count | Dependencies |
|-----------|------------|--------------|
| redis_test.go | 4 | Redis |
| router_test.go | 3 | Full stack |

### Benchmark Tests
| Test File | Benchmarks |
|-----------|------------|
| limiter_test.go | BenchmarkCheck, BenchmarkCheckParallel |

### Test Run Results
- Unit tests: FAIL (expected - no implementation)
- Compilation errors point to missing types/functions

### Ready for Review: Yes
```

## Checklist Before User Review

- [ ] All test files created per plan
- [ ] Table-driven tests used where appropriate
- [ ] Mocks created for dependencies
- [ ] Integration tests have build tags
- [ ] Tests fail correctly (compilation or assertion)
- [ ] Test patterns match existing codebase
- [ ] Edge cases from AC are covered

## User Review Gate

**STOP HERE AND WAIT FOR USER REVIEW**

The user must review and approve test cases before implementation proceeds. This ensures:
1. Test coverage is adequate
2. Edge cases are not missed
3. Test patterns are appropriate
4. The contract (interface) makes sense

## Next Phase

→ [Implementation](05-implementation.md) (after user approval)

## Go Testing Best Practices

### Test Naming
```go
// Good: Descriptive, follows pattern
func TestService_ProcessRequest_ValidInput(t *testing.T)
func TestService_ProcessRequest_EmptyInput_ReturnsError(t *testing.T)

// Bad: Vague
func TestProcess(t *testing.T)
func Test1(t *testing.T)
```

### Subtests for Organization
```go
func TestService(t *testing.T) {
    t.Run("ProcessRequest", func(t *testing.T) {
        t.Run("valid input", func(t *testing.T) { ... })
        t.Run("invalid input", func(t *testing.T) { ... })
    })

    t.Run("HandleWebhook", func(t *testing.T) {
        t.Run("valid signature", func(t *testing.T) { ... })
        t.Run("invalid signature", func(t *testing.T) { ... })
    })
}
```

### Test Isolation
```go
func TestFeature(t *testing.T) {
    // Each test gets fresh state
    t.Parallel() // Run in parallel if no shared state

    // Use t.Cleanup for teardown
    t.Cleanup(func() {
        // Clean up resources
    })
}
```

### Assertion Patterns
```go
// Using testify (if in project)
assert.Equal(t, expected, actual)
assert.NoError(t, err)
require.NotNil(t, result) // Fails fast

// Using standard library
if got != want {
    t.Errorf("ProcessRequest() = %v, want %v", got, want)
}

// For complex comparisons
if diff := cmp.Diff(want, got); diff != "" {
    t.Errorf("mismatch (-want +got):\n%s", diff)
}
```

### Testing Errors
```go
// Test specific error types
if !errors.Is(err, ErrNotFound) {
    t.Errorf("expected ErrNotFound, got %v", err)
}

// Test error contains message
if err == nil || !strings.Contains(err.Error(), "invalid") {
    t.Errorf("expected error containing 'invalid', got %v", err)
}
```

## Example: Rate Limiter Tests

```go
package ratelimit

import (
    "context"
    "testing"
    "time"
)

func TestRateLimiter_Check(t *testing.T) {
    tests := []struct {
        name          string
        setup         func(*mockRedis)
        key           string
        wantAllowed   bool
        wantRemaining int
        wantErr       bool
    }{
        {
            name: "first request is allowed",
            setup: func(m *mockRedis) {
                m.IncrByFunc = func(ctx context.Context, key string, val int64) (int64, error) {
                    return 1, nil
                }
            },
            key:           "ip:1.2.3.4",
            wantAllowed:   true,
            wantRemaining: 99,
        },
        {
            name: "request at limit is denied",
            setup: func(m *mockRedis) {
                m.IncrByFunc = func(ctx context.Context, key string, val int64) (int64, error) {
                    return 101, nil
                }
            },
            key:           "ip:1.2.3.4",
            wantAllowed:   false,
            wantRemaining: 0,
        },
        {
            name: "redis error returns error",
            setup: func(m *mockRedis) {
                m.IncrByFunc = func(ctx context.Context, key string, val int64) (int64, error) {
                    return 0, errors.New("connection refused")
                }
            },
            key:     "ip:1.2.3.4",
            wantErr: true,
        },
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            mock := &mockRedis{}
            tt.setup(mock)

            limiter := NewRateLimiter(Config{
                Limit:  100,
                Window: time.Minute,
            }, mock)

            result, err := limiter.Check(context.Background(), tt.key)

            if (err != nil) != tt.wantErr {
                t.Errorf("Check() error = %v, wantErr %v", err, tt.wantErr)
                return
            }

            if !tt.wantErr {
                if result.Allowed != tt.wantAllowed {
                    t.Errorf("Allowed = %v, want %v", result.Allowed, tt.wantAllowed)
                }
                if result.Remaining != tt.wantRemaining {
                    t.Errorf("Remaining = %v, want %v", result.Remaining, tt.wantRemaining)
                }
            }
        })
    }
}

type mockRedis struct {
    IncrByFunc func(ctx context.Context, key string, val int64) (int64, error)
    ExpireFunc func(ctx context.Context, key string, ttl time.Duration) error
}

func (m *mockRedis) IncrBy(ctx context.Context, key string, val int64) (int64, error) {
    return m.IncrByFunc(ctx, key, val)
}

func (m *mockRedis) Expire(ctx context.Context, key string, ttl time.Duration) error {
    if m.ExpireFunc != nil {
        return m.ExpireFunc(ctx, key, ttl)
    }
    return nil
}
```
