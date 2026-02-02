# Acceptance Criteria Template

Copy this template when creating acceptance criteria for a new task.

---

## Acceptance Criteria: [ISSUE_ID] - [TITLE]

**Created**: [DATE]
**Author**: [NAME]
**Status**: Draft | In Review | Approved

### Summary

[1-2 sentence description of what this feature/fix accomplishes]

---

## Functional Acceptance Criteria

### AC-1: [Descriptive Title]

**Priority**: Must Have | Should Have | Nice to Have

- **GIVEN** [initial state or precondition]
- **WHEN** [action or trigger]
- **THEN** [expected outcome]

**Edge Cases**:
- [Edge case 1]
- [Edge case 2]

**Linked Tests**: UT-1, UT-2, IT-1

---

### AC-2: [Descriptive Title]

**Priority**: Must Have | Should Have | Nice to Have

- **GIVEN** [initial state or precondition]
- **WHEN** [action or trigger]
- **THEN** [expected outcome]

**Edge Cases**:
- [Edge case 1]

**Linked Tests**: UT-3, IT-1

---

### AC-3: Error Handling - [Error Type]

**Priority**: Must Have

- **GIVEN** [error condition]
- **WHEN** [action that triggers error]
- **THEN** [expected error behavior]

**Linked Tests**: UT-4, UT-5

---

## Non-Functional Acceptance Criteria

### NFC-1: Performance

| Metric | Requirement | Measurement Method |
|--------|-------------|-------------------|
| Response time (p50) | < 50ms | Load test |
| Response time (p99) | < 200ms | Load test |
| Throughput | > 1000 req/s | Benchmark |
| Memory usage | < 100MB | Profiling |

**Linked Tests**: ST-1, ST-2

---

### NFC-2: Security

- [ ] Input validation on all user inputs
- [ ] No sensitive data in logs
- [ ] Authentication required (if applicable)
- [ ] Authorization checks (if applicable)

---

### NFC-3: Observability

- [ ] Structured logging for key operations
- [ ] Metrics exposed for monitoring
- [ ] Tracing spans for distributed operations (if applicable)

**Metrics to Add**:
| Metric Name | Type | Labels |
|-------------|------|--------|
| `feature_requests_total` | Counter | `status`, `type` |
| `feature_duration_seconds` | Histogram | `operation` |

---

### NFC-4: Compatibility

- [ ] Backward compatible with existing API
- [ ] No breaking changes to public interfaces
- [ ] Database migrations are reversible

---

## Test Specifications

### Unit Tests

| ID | Description | Test File | Covers |
|----|-------------|-----------|--------|
| UT-1 | [Test description] | `feature_test.go` | AC-1 |
| UT-2 | [Test description] | `feature_test.go` | AC-1 |
| UT-3 | [Test description] | `feature_test.go` | AC-2 |
| UT-4 | [Test description] | `feature_test.go` | AC-3 |
| UT-5 | [Test description] | `feature_test.go` | AC-3 |

---

### Integration Tests

| ID | Description | Test File | Dependencies | Covers |
|----|-------------|-----------|--------------|--------|
| IT-1 | [Test description] | `feature_integration_test.go` | Database | AC-1, AC-2 |
| IT-2 | [Test description] | `feature_integration_test.go` | Redis | AC-2 |

---

### Stress/Load Tests

| ID | Description | Type | Target | Covers |
|----|-------------|------|--------|--------|
| ST-1 | [Test description] | Benchmark | p99 < 200ms | NFC-1 |
| ST-2 | [Test description] | Load test | 1000 req/s | NFC-1 |

---

## Test Infrastructure Requirements

### Mocks Needed

- [ ] `MockDependencyA` - for [purpose]
- [ ] `MockDependencyB` - for [purpose]

### Test Fixtures

- [ ] [Fixture 1 description]
- [ ] [Fixture 2 description]

### Test Utilities

- [ ] [Utility 1 description]
- [ ] [Utility 2 description]

---

## Traceability Matrix

| Acceptance Criteria | Unit Tests | Integration Tests | Stress Tests |
|--------------------|------------|-------------------|--------------|
| AC-1 | UT-1, UT-2 | IT-1 | - |
| AC-2 | UT-3 | IT-1, IT-2 | - |
| AC-3 | UT-4, UT-5 | - | - |
| NFC-1 | - | - | ST-1, ST-2 |

---

## Out of Scope

Explicitly list what is NOT included:

- [Item 1]
- [Item 2]

---

## Open Questions

| # | Question | Status | Answer |
|---|----------|--------|--------|
| 1 | [Question] | Open / Resolved | [Answer if resolved] |
| 2 | [Question] | Open / Resolved | [Answer if resolved] |

---

## Approval

- [ ] **Product Owner**: [Name] - [Date]
- [ ] **Tech Lead**: [Name] - [Date]
- [ ] **QA**: [Name] - [Date]

---

## Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | [Date] | [Name] | Initial draft |
