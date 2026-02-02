# Implementation Plan Template

Copy this template when creating an implementation plan for a new task.

---

## Implementation Plan: [ISSUE_ID] - [TITLE]

**Created**: [DATE]
**Author**: [NAME]
**Status**: Draft | In Review | Approved

---

### Summary

[2-3 sentence summary of what will be implemented and the high-level approach]

---

## Prerequisites

Before implementation can begin:

- [ ] Acceptance criteria approved
- [ ] Test specifications complete
- [ ] Dependencies available
- [ ] Environment ready

---

## Files Overview

### Files to Create

| File Path | Purpose | LOC Estimate |
|-----------|---------|--------------|
| `internal/feature/service.go` | Core business logic | ~150 |
| `internal/feature/service_test.go` | Unit tests | ~200 |
| `internal/feature/handler.go` | HTTP handler | ~80 |
| `internal/feature/handler_test.go` | Handler tests | ~120 |

### Files to Modify

| File Path | Changes | LOC Estimate |
|-----------|---------|--------------|
| `internal/api/router.go` | Add route for new endpoint | ~5 |
| `internal/config/config.go` | Add new config fields | ~10 |
| `go.mod` | Add new dependency | ~2 |

---

## Implementation Sequence

### Phase 1: Foundation

**Goal**: Set up types, interfaces, and make tests compilable

| Step | File | Description | Depends On |
|------|------|-------------|------------|
| 1.1 | `go.mod` | Add dependencies | - |
| 1.2 | `internal/feature/types.go` | Define core types | 1.1 |
| 1.3 | `internal/feature/interface.go` | Define interfaces | 1.2 |

**Checkpoint**: Types defined, tests should compile

---

### Phase 2: Unit Tests

**Goal**: Write failing unit tests (TDD - Red phase)

| Step | File | Description | Depends On |
|------|------|-------------|------------|
| 2.1 | `internal/feature/mocks_test.go` | Create test mocks | 1.3 |
| 2.2 | `internal/feature/service_test.go` | Service unit tests | 2.1 |
| 2.3 | `internal/feature/handler_test.go` | Handler unit tests | 2.1 |

**Checkpoint**: Tests written, all failing, USER REVIEW

---

### Phase 3: Core Implementation

**Goal**: Implement to make unit tests pass (TDD - Green phase)

| Step | File | Description | Depends On |
|------|------|-------------|------------|
| 3.1 | `internal/feature/service.go` | Implement service | 2.2 |
| 3.2 | `internal/feature/handler.go` | Implement handler | 2.3, 3.1 |

**Checkpoint**: Unit tests passing

---

### Phase 4: Integration

**Goal**: Wire components together and verify integration

| Step | File | Description | Depends On |
|------|------|-------------|------------|
| 4.1 | `internal/config/config.go` | Add configuration | 3.1 |
| 4.2 | `internal/api/router.go` | Add routing | 3.2, 4.1 |
| 4.3 | `internal/feature/integration_test.go` | Integration tests | 4.2 |

**Checkpoint**: Integration tests passing

---

### Phase 5: Polish

**Goal**: Final cleanup and verification

| Step | File | Description | Depends On |
|------|------|-------------|------------|
| 5.1 | All | Code review fixes | 4.3 |
| 5.2 | All | Lint/format | 5.1 |
| 5.3 | - | Final test run | 5.2 |

**Checkpoint**: Ready for merge

---

## Detailed Changes

### `internal/feature/types.go` (NEW)

**Purpose**: Core domain types

**Contents**:
```go
package feature

// Request represents an incoming feature request
type Request struct {
    ID     string
    Data   []byte
    UserID string
}

// Response represents the feature response
type Response struct {
    Success bool
    Result  string
    Error   string
}

// Config holds feature configuration
type Config struct {
    Enabled bool
    Limit   int
    Timeout time.Duration
}
```

**Patterns to Follow**: Similar to `internal/other/types.go`

---

### `internal/feature/interface.go` (NEW)

**Purpose**: Interface definitions for dependency injection

**Contents**:
```go
package feature

// Service defines the feature service interface
type Service interface {
    Process(ctx context.Context, req Request) (Response, error)
}

// Repository defines data access interface
type Repository interface {
    Get(ctx context.Context, id string) (*Entity, error)
    Save(ctx context.Context, entity *Entity) error
}
```

---

### `internal/feature/service.go` (NEW)

**Purpose**: Core business logic implementation

**Key Functions**:
- `NewService(cfg Config, repo Repository) Service`
- `func (s *service) Process(ctx context.Context, req Request) (Response, error)`

**Error Handling**:
- Invalid request → `ErrInvalidRequest`
- Not found → `ErrNotFound`
- Timeout → `context.DeadlineExceeded`

**Logging**:
- Info: Successful processing
- Warn: Rate limit approached
- Error: Processing failures

---

### `internal/api/router.go` (MODIFY)

**Current State**:
```go
func SetupRoutes(r *mux.Router) {
    r.HandleFunc("/api/v1/existing", existingHandler)
}
```

**After Change**:
```go
func SetupRoutes(r *mux.Router, featureSvc feature.Service) {
    r.HandleFunc("/api/v1/existing", existingHandler)
    r.HandleFunc("/api/v1/feature", feature.NewHandler(featureSvc).Handle)
}
```

---

## Dependencies

### External Dependencies

| Dependency | Version | Purpose |
|------------|---------|---------|
| `github.com/example/lib` | v1.2.3 | [Purpose] |

### Internal Dependencies

| Package | Dependency Type |
|---------|-----------------|
| `internal/config` | Configuration |
| `internal/logging` | Structured logging |
| `internal/metrics` | Prometheus metrics |

### Dependency Graph

```
feature.Handler
    └── feature.Service
            ├── feature.Repository
            │       └── database.Client
            └── cache.Client
```

---

## Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| [Risk 1] | Low/Med/High | Low/Med/High | [Mitigation strategy] |
| [Risk 2] | Low/Med/High | Low/Med/High | [Mitigation strategy] |
| [Risk 3] | Low/Med/High | Low/Med/High | [Mitigation strategy] |

---

## Review Checkpoints

| Checkpoint | After Step | Review Focus |
|------------|------------|--------------|
| Tests Review | Phase 2 | Test coverage, edge cases, patterns |
| Core Review | Phase 3 | Logic correctness, error handling |
| Integration Review | Phase 4 | Wiring, configuration, observability |
| Final Review | Phase 5 | Overall quality, ready for merge |

---

## Testing Strategy

### Unit Testing

- Mock all external dependencies
- Table-driven tests for all business logic
- Test error paths explicitly
- Target: 80%+ coverage

### Integration Testing

- Use test database/cache instances
- Test full request-response cycle
- Verify error propagation
- Build tag: `//go:build integration`

### Performance Testing

- Benchmark critical paths
- Compare against baseline
- Test under concurrent load

---

## Rollback Plan

If issues are discovered after deployment:

1. **Immediate**: [How to disable/rollback quickly]
2. **Short-term**: [What to revert]
3. **Investigation**: [How to diagnose]

---

## Open Questions

| # | Question | Impact | Status |
|---|----------|--------|--------|
| 1 | [Question] | Blocks Phase X | Open/Resolved |

---

## Approval

- [ ] **Plan Approved By**: [Name] - [Date]
- [ ] **Ready to Implement**: Yes

---

## Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | [Date] | [Name] | Initial plan |
