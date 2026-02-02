# Phase 2: Acceptance Criteria

**Goal**: Define precisely what "done" looks like, including testable criteria and test specifications.

## When to Use

After completing [Context Gathering](01-context-gathering.md), when you have a clear understanding of the task.

## Inputs Required

- Completed context summary from Phase 1
- Access to existing test patterns in the codebase

## Process

### Step 1: Define Functional Acceptance Criteria

For each user-facing behavior, write a criterion in this format:

```
GIVEN [precondition]
WHEN [action]
THEN [expected result]
```

**Guidelines:**
- Each criterion should be independently testable
- Avoid ambiguous words: "fast", "user-friendly", "properly"
- Include both happy path and error cases
- Consider edge cases explicitly

### Step 2: Define Non-Functional Criteria

Document requirements that aren't about behavior:

- **Performance**: Response times, throughput, resource usage
- **Security**: Authentication, authorization, input validation
- **Observability**: Logging, metrics, tracing
- **Compatibility**: Backward compatibility, API contracts

### Step 3: Specify Test Requirements

For each acceptance criterion, define what tests are needed:

#### Unit Tests
Tests for individual functions/methods in isolation.

```markdown
### Unit Test: [Test Name]
- **Package**: `internal/feature/`
- **Function Under Test**: `ProcessRequest()`
- **Test Cases**:
  1. Valid input returns expected output
  2. Invalid input returns appropriate error
  3. Edge case: empty input
  4. Edge case: maximum size input
```

#### Integration Tests
Tests that verify components work together.

```markdown
### Integration Test: [Test Name]
- **Scope**: API handler → Service → Repository
- **Setup**: Test database with seed data
- **Test Cases**:
  1. Full flow from HTTP request to database write
  2. Error propagation from repository to HTTP response
```

#### Stress/Load Tests (if applicable)
Tests for performance under load.

```markdown
### Stress Test: [Test Name]
- **Type**: Benchmark / Load test
- **Target**: [Performance requirement]
- **Test Cases**:
  1. Sustained load at expected traffic
  2. Burst traffic handling
  3. Resource cleanup under load
```

### Step 4: Identify Test Helpers Needed

List any test utilities that need to be created:

- [ ] Mock for `ExternalService`
- [ ] Test fixtures for common scenarios
- [ ] Builder pattern for test data
- [ ] Custom assertions

### Step 5: Map Criteria to Tests

Create a traceability matrix:

| Acceptance Criterion | Unit Tests | Integration Tests | Stress Tests |
|---------------------|------------|-------------------|--------------|
| AC-1: User can... | UT-1, UT-2 | IT-1 | - |
| AC-2: System returns... | UT-3 | IT-1 | ST-1 |

## Output

Use the [Acceptance Criteria Template](../templates/acceptance-criteria.md) to document:

```markdown
## Acceptance Criteria: [ISSUE_ID]

### Functional Criteria

#### AC-1: [Title]
- GIVEN [precondition]
- WHEN [action]
- THEN [result]
- **Tests**: UT-1, UT-2, IT-1

#### AC-2: [Title]
...

### Non-Functional Criteria

#### NFC-1: Performance
- [Requirement]
- **Tests**: ST-1

### Test Specifications

#### Unit Tests
- UT-1: [Description]
- UT-2: [Description]

#### Integration Tests
- IT-1: [Description]

#### Stress Tests
- ST-1: [Description]

### Test Infrastructure Needed
- [ ] [Helper/mock needed]

### Acceptance Criteria Approved: [ ]
```

## Checklist Before Proceeding

- [ ] All functional behaviors have acceptance criteria
- [ ] Non-functional requirements documented
- [ ] Each criterion has mapped tests
- [ ] Test types appropriate for each criterion
- [ ] Edge cases explicitly covered
- [ ] Error cases explicitly covered
- [ ] User has reviewed and approved criteria

## Next Phase

→ [Planning](03-planning.md)

## Go-Specific Testing Patterns

### Table-Driven Tests (Preferred)
```go
func TestProcessRequest(t *testing.T) {
    tests := []struct {
        name    string
        input   Request
        want    Response
        wantErr bool
    }{
        {
            name:  "valid request",
            input: Request{ID: "123"},
            want:  Response{Status: "ok"},
        },
        {
            name:    "empty ID returns error",
            input:   Request{ID: ""},
            wantErr: true,
        },
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            got, err := ProcessRequest(tt.input)
            if (err != nil) != tt.wantErr {
                t.Errorf("error = %v, wantErr %v", err, tt.wantErr)
                return
            }
            if !reflect.DeepEqual(got, tt.want) {
                t.Errorf("got = %v, want %v", got, tt.want)
            }
        })
    }
}
```

### Integration Tests with Build Tags
```go
//go:build integration

package feature_test

func TestFeatureIntegration(t *testing.T) {
    // Setup test database, external services, etc.
}
```

### Benchmark Tests
```go
func BenchmarkProcessRequest(b *testing.B) {
    input := Request{ID: "123"}
    for i := 0; i < b.N; i++ {
        ProcessRequest(input)
    }
}
```

## Common Mistakes

### Vague Criteria
**Bad**: "The API should be fast"
**Good**: "The API responds within 100ms at p99 for requests under 1KB"

### Missing Error Cases
**Bad**: Only testing the happy path
**Good**: Explicit criteria for each error condition

### Over-Testing
**Bad**: Integration test for pure function logic
**Good**: Unit test for logic, integration test for wiring

### Under-Testing
**Bad**: Only unit tests for complex multi-component flow
**Good**: Integration test to verify components work together

## Example

### From Context (Rate Limiting)

```markdown
## Acceptance Criteria: BACKEND-789

### Functional Criteria

#### AC-1: Unauthenticated rate limiting
- GIVEN an unauthenticated client at IP 1.2.3.4
- WHEN the client makes 101 requests within 1 minute
- THEN the 101st request returns HTTP 429 with Retry-After header

#### AC-2: Authenticated rate limiting
- GIVEN an authenticated user with ID "user123"
- WHEN the user makes 1001 requests within 1 minute
- THEN the 1001st request returns HTTP 429

#### AC-3: Rate limit recovery
- GIVEN a client that has been rate limited
- WHEN the rate limit window expires
- THEN subsequent requests succeed

#### AC-4: Distributed rate limiting
- GIVEN the API running on multiple instances
- WHEN a client makes requests across instances
- THEN the rate limit is enforced globally (via Redis)

### Non-Functional Criteria

#### NFC-1: Performance
- Rate limit check adds < 5ms latency at p99
- Redis connection pool handles 10k concurrent checks

#### NFC-2: Observability
- Rate limit hits logged with client identifier
- Prometheus metrics for rate limit hits/misses

### Test Specifications

#### Unit Tests
- UT-1: Rate limiter correctly counts requests
- UT-2: Rate limiter resets after window
- UT-3: Rate limiter extracts correct key (IP vs user)
- UT-4: 429 response includes correct headers

#### Integration Tests
- IT-1: Middleware integrates with router correctly
- IT-2: Redis backend persists counts across requests
- IT-3: Multiple instances share rate limit state

#### Stress Tests
- ST-1: Rate limiter handles 10k concurrent requests
- ST-2: Redis connection pool under sustained load

### Test Infrastructure Needed
- [ ] Mock Redis client for unit tests
- [ ] Test Redis instance for integration tests
- [ ] Rate limit test helper to generate burst traffic
```
