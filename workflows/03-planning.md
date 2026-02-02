# Phase 3: Planning

**Goal**: Create a detailed implementation plan that the user reviews before any code is written.

## When to Use

After [Acceptance Criteria](02-acceptance-criteria.md) is approved and all tests are specified.

## Inputs Required

- Completed context summary
- Approved acceptance criteria with test specifications
- Codebase exploration from Phase 1

## Process

### Step 1: Identify All Files to Change

List every file that will be created or modified:

```markdown
### Files to Create
- `internal/ratelimit/limiter.go` - Core rate limiting logic
- `internal/ratelimit/limiter_test.go` - Unit tests
- `internal/ratelimit/middleware.go` - HTTP middleware
- `internal/ratelimit/middleware_test.go` - Middleware tests

### Files to Modify
- `internal/api/router.go` - Add middleware to chain
- `internal/config/config.go` - Add rate limit config
- `go.mod` - Add Redis dependency
```

### Step 2: Define the Implementation Sequence

Order matters. Dependencies should be implemented first:

```markdown
### Implementation Order

1. **Add dependencies** (go.mod)
   - No code depends on this, but everything else does

2. **Create core types and interfaces** (limiter.go)
   - Define RateLimiter interface
   - Define Config struct
   - No implementation yet

3. **Write unit tests for core logic** (limiter_test.go)
   - Tests will fail - this is TDD
   - Covers UT-1, UT-2, UT-3

4. **Implement core logic** (limiter.go)
   - Implement to make tests pass

5. **Add middleware** (middleware.go)
   - Depends on core types

6. **Write middleware tests** (middleware_test.go)
   - Covers UT-4

7. **Integration with router** (router.go)
   - Final wiring

8. **Integration tests**
   - Covers IT-1, IT-2, IT-3
```

### Step 3: Detail Each Change

For each file, describe what changes:

```markdown
### `internal/ratelimit/limiter.go` (NEW)

**Purpose**: Core rate limiting logic

**Contents**:
- `type Config struct` - holds limits, window duration
- `type RateLimiter interface` - defines Check() method
- `type redisLimiter struct` - Redis-backed implementation
- `func NewRedisLimiter(cfg Config, client redis.Client) RateLimiter`
- `func (r *redisLimiter) Check(key string) (allowed bool, err error)`

**Patterns to Follow**:
- Similar to `internal/cache/cache.go` interface pattern
- Error handling like `internal/api/handlers/`

**Dependencies**:
- `github.com/redis/go-redis/v9`
```

### Step 4: Identify Risks and Mitigations

What could go wrong?

```markdown
### Risks

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| Redis unavailable | Medium | High | Fail-open with logging |
| Performance regression | Low | Medium | Benchmark tests |
| Breaking existing clients | Low | High | Integration tests |
```

### Step 5: Define Review Checkpoints

Where should implementation pause for review?

```markdown
### Review Checkpoints

1. **After test creation** (Phase 4 complete)
   - Review test coverage
   - Verify test patterns match codebase

2. **After core implementation**
   - Review before middleware integration

3. **After full implementation**
   - Final review before merge
```

## Output

Use the [Implementation Plan Template](../templates/implementation-plan.md):

```markdown
## Implementation Plan: [ISSUE_ID]

### Summary
[1-2 sentence summary of what will be built]

### Files Overview
| File | Action | Purpose |
|------|--------|---------|
| path/to/file.go | Create/Modify | Brief purpose |

### Implementation Sequence
1. [Step with files and purpose]
2. [Step with files and purpose]
...

### Detailed Changes
#### [filename]
[Details of changes]

### Risks and Mitigations
[Table of risks]

### Review Checkpoints
[List of pause points]

### Estimated Scope
- New files: X
- Modified files: Y
- New tests: Z

### Ready to Implement: [ ] (User approval required)
```

## Checklist Before Proceeding

- [ ] All files identified (create and modify)
- [ ] Implementation sequence makes sense
- [ ] Dependencies ordered correctly
- [ ] Each change detailed enough to implement
- [ ] Risks identified with mitigations
- [ ] Review checkpoints defined
- [ ] **USER HAS APPROVED THE PLAN**

## Next Phase

→ [Test Creation](04-test-creation.md)

## Planning Principles

### 1. Small Increments
Each step should be:
- Independently testable
- Reviewable in isolation
- Revertible if needed

### 2. Tests Before Code
Plan to write tests first for each component. The sequence should be:
```
types → tests → implementation → integration
```

### 3. Fail Fast
Order implementation so failures are caught early:
- Core logic before integration
- Unit tests before integration tests
- Critical paths before edge cases

### 4. Explicit Dependencies
Make dependencies between steps clear:
```
Step 3 depends on: Step 1, Step 2
Step 3 blocks: Step 4, Step 5
```

## Common Mistakes

### Planning Too Little
**Problem**: "I'll figure it out as I go"
**Result**: Rework, inconsistent patterns, missed edge cases
**Solution**: Force yourself to detail each file change

### Planning Too Much
**Problem**: 50-page design doc for a small feature
**Result**: Analysis paralysis, outdated plans
**Solution**: Plan at the file/function level, not line-by-line

### Wrong Order
**Problem**: Implementing integration before core logic
**Result**: Hard to test, cascading changes
**Solution**: Always: interfaces → tests → implementation → integration

### Missing Dependencies
**Problem**: Not realizing Step 5 needs Step 2 complete
**Result**: Blocked work, context switching
**Solution**: Explicitly map dependencies

## Example

### Rate Limiting Implementation Plan

```markdown
## Implementation Plan: BACKEND-789

### Summary
Add configurable rate limiting to public API endpoints using Redis
for distributed state, with middleware integration into the existing
router chain.

### Files Overview
| File | Action | Purpose |
|------|--------|---------|
| go.mod | Modify | Add redis dependency |
| internal/config/config.go | Modify | Add RateLimit config |
| internal/ratelimit/limiter.go | Create | Core rate limiting logic |
| internal/ratelimit/limiter_test.go | Create | Unit tests |
| internal/ratelimit/middleware.go | Create | HTTP middleware |
| internal/ratelimit/middleware_test.go | Create | Middleware tests |
| internal/ratelimit/redis.go | Create | Redis backend |
| internal/ratelimit/redis_test.go | Create | Redis integration tests |
| internal/api/router.go | Modify | Add middleware to chain |

### Implementation Sequence

1. **Dependencies and Config** [30 min]
   - Modify `go.mod`: add `github.com/redis/go-redis/v9`
   - Modify `internal/config/config.go`: add RateLimitConfig struct
   - No tests needed for config (covered by existing config tests)

2. **Core Types and Interface** [15 min]
   - Create `internal/ratelimit/limiter.go`
   - Define `RateLimiter` interface with `Check(key string) Result`
   - Define `Result` struct with `Allowed bool`, `Remaining int`, `ResetAt time.Time`
   - Define `Config` struct

3. **Unit Tests for Core Logic** [45 min]
   - Create `internal/ratelimit/limiter_test.go`
   - Test cases: UT-1, UT-2, UT-3 from acceptance criteria
   - Use mock Redis client
   - Tests will fail initially (TDD)

4. **Implement Core Logic** [1 hr]
   - Implement `redisLimiter` in `limiter.go`
   - Sliding window algorithm using Redis MULTI/EXEC
   - Make unit tests pass

5. **Redis Backend** [30 min]
   - Create `internal/ratelimit/redis.go`
   - Connection pool management
   - Retry logic

6. **Redis Integration Tests** [30 min]
   - Create `internal/ratelimit/redis_test.go` (build tag: integration)
   - Test against real Redis
   - Covers IT-2 from acceptance criteria

7. **HTTP Middleware** [30 min]
   - Create `internal/ratelimit/middleware.go`
   - Extract key from request (IP or user ID)
   - Set response headers

8. **Middleware Tests** [30 min]
   - Create `internal/ratelimit/middleware_test.go`
   - Test header setting, 429 responses
   - Covers UT-4

9. **Router Integration** [15 min]
   - Modify `internal/api/router.go`
   - Add rate limit middleware to public routes
   - Covers IT-1

10. **Full Integration Test** [30 min]
    - Add test to `internal/api/router_test.go`
    - End-to-end rate limiting verification
    - Covers IT-3

### Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| Redis unavailable at runtime | Medium | High | Fail-open mode with alert |
| Performance impact | Low | Medium | Benchmark tests, connection pool tuning |
| Race conditions in limit check | Medium | Medium | Use Redis MULTI/EXEC atomic ops |

### Review Checkpoints

1. **After Step 3**: Review test cases before implementation
2. **After Step 6**: Review core logic and Redis integration
3. **After Step 10**: Final review before merge

### Ready to Implement: [ ]
```
