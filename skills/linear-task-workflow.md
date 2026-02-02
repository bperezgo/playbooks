# Skill: Linear Task Workflow

**Trigger**: `/linear-task-workflow [ISSUE_ID]` or when user says "implement Linear task [ID]"

## Description

Complete workflow for implementing a Linear task using TDD methodology. This skill orchestrates all five phases of the development workflow:

1. Context Gathering
2. Acceptance Criteria
3. Planning
4. Test Creation
5. Implementation

## Usage

```
/linear-task-workflow TEAM-123
```

Or conversationally:
- "Let's implement TEAM-123 from Linear"
- "Start working on Linear task TEAM-123"
- "Begin the workflow for TEAM-123"

## Workflow Execution

### Phase 1: Context Gathering

**Objective**: Understand the task completely before any other work.

**Actions**:
1. Fetch Linear issue using MCP or GraphQL API:
   ```
   Get full details of Linear issue [ISSUE_ID]:
   - Title and description
   - Acceptance criteria (if pre-defined)
   - Parent project/initiative
   - Related issues
   - Comments
   - Priority and labels
   ```

2. Explore codebase for technical context:
   - Identify relevant packages
   - Find similar implementations
   - Note existing patterns

3. Identify and resolve ambiguities:
   - List unclear requirements
   - Ask user for clarification
   - Do not proceed with unknowns

**Output**: Context summary document

**Gate**: Confirm with user that context is complete before proceeding.

---

### Phase 2: Acceptance Criteria

**Objective**: Define testable criteria for what "done" means.

**Actions**:
1. Create acceptance criteria in GIVEN/WHEN/THEN format
2. Define non-functional requirements (performance, security, etc.)
3. Specify tests for each criterion:
   - Unit tests
   - Integration tests
   - Stress tests (if applicable)
4. Map criteria to tests (traceability matrix)

**Output**: Acceptance criteria document using template

**Gate**: User must approve acceptance criteria before proceeding.

---

### Phase 3: Planning

**Objective**: Create detailed implementation plan.

**Actions**:
1. List all files to create/modify
2. Define implementation sequence with dependencies
3. Detail changes for each file
4. Identify risks and mitigations
5. Define review checkpoints

**Output**: Implementation plan using template

**Gate**: USER MUST APPROVE PLAN before any code is written.

---

### Phase 4: Test Creation (TDD)

**Objective**: Write all tests before implementation.

**Actions**:
1. Create test file structure
2. Write table-driven unit tests
3. Create mocks for dependencies
4. Write integration test setup
5. Write benchmark tests (if needed)
6. Verify tests fail correctly (no implementation yet)

**Output**:
- Test files created
- All tests failing (expected)
- Test summary document

**Gate**: USER MUST REVIEW AND APPROVE TESTS before implementation.

---

### Phase 5: Implementation

**Objective**: Implement code to pass all tests.

**Actions**:
1. Implement types and interfaces first
2. Implement core logic (make unit tests pass)
3. Implement integration points
4. Run full test suite
5. Address any failing tests
6. Run linter and fix issues

**Output**:
- All implementation code
- All tests passing
- Coverage report

**Gate**: Final review before marking complete.

---

## State Management

The workflow maintains state across messages:

```
Current Phase: [1-5]
Issue ID: [ISSUE_ID]
Context Complete: [Yes/No]
AC Approved: [Yes/No]
Plan Approved: [Yes/No]
Tests Approved: [Yes/No]
Implementation Complete: [Yes/No]
```

## Error Handling

### Linear Connection Failed
```
Unable to connect to Linear. Options:
1. Check MCP configuration (see setup/linear-mcp-setup.md)
2. Provide issue details manually
3. Use GraphQL API directly
```

### Missing Information
```
Cannot proceed - missing information:
- [List of missing items]

Please provide these details or update the Linear issue.
```

### Test Failures During Implementation
```
Tests failing after implementation:
- [List of failing tests]

Options:
1. Fix implementation to match test expectations
2. Review if test expectations are correct
3. Discuss discrepancy with user
```

## Templates Used

- [Acceptance Criteria Template](../templates/acceptance-criteria.md)
- [Implementation Plan Template](../templates/implementation-plan.md)
- [Test Specification Template](../templates/test-specification.md)

## Workflows Referenced

- [Context Gathering](../workflows/01-context-gathering.md)
- [Acceptance Criteria](../workflows/02-acceptance-criteria.md)
- [Planning](../workflows/03-planning.md)
- [Test Creation](../workflows/04-test-creation.md)
- [Implementation](../workflows/05-implementation.md)

## Example Session

```
User: /linear-task-workflow BACKEND-456

Claude: Starting workflow for BACKEND-456...

## Phase 1: Context Gathering

Fetching Linear issue BACKEND-456...

**BACKEND-456: Add webhook retry mechanism**

Description: When webhooks fail to deliver, we need to retry them
with exponential backoff.

Priority: High
Labels: webhooks, reliability
Parent: Project "Webhook Infrastructure"

Let me explore the codebase for context...

[Explores relevant packages]

### Context Summary

**Problem**: Webhook deliveries currently fail silently with no retry.

**Technical Context**:
- Webhooks sent from `internal/webhooks/sender.go`
- Uses HTTP client from `internal/http/`
- No existing retry mechanism

**Clarification needed**:
1. What's the maximum retry count?
2. What's the backoff strategy (linear, exponential)?
3. Should failed webhooks be stored for manual retry?

User: Max 5 retries, exponential backoff starting at 1s, yes store
for manual retry.

Claude: Got it. Context complete. Ready for acceptance criteria?

User: Yes

Claude: ## Phase 2: Acceptance Criteria

### AC-1: Automatic retry on failure
- GIVEN a webhook delivery fails with 5xx or timeout
- WHEN the failure is detected
- THEN the webhook is queued for retry with exponential backoff

### AC-2: Retry limits
- GIVEN a webhook has been retried 5 times
- WHEN the 5th retry fails
- THEN the webhook is marked as permanently failed

[... continues through all phases ...]
```

## Configuration

To customize this workflow, create a `.claude/workflow-config.yaml`:

```yaml
workflow:
  require_ac_approval: true
  require_plan_approval: true
  require_test_approval: true
  coverage_target: 80
  run_integration_tests: true
  run_benchmarks: false
```
