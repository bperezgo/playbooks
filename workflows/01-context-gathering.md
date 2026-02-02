# Phase 1: Context Gathering

**Goal**: Fully understand the task before any implementation work begins.

## When to Use

Start here when you receive a new task from Linear, whether it's a feature, bug fix, or technical task.

## Inputs Required

- Linear issue ID (e.g., `LIN-123`, `TEAM-456`)
- Access to the codebase

## Process

### Step 1: Fetch the Linear Issue

```
Get the full details of Linear issue [ISSUE_ID], including:
- Title and description
- Acceptance criteria (if defined)
- Parent initiative/project
- Related issues
- Comments and discussion
- Priority and labels
```

Claude will use the Linear MCP to retrieve this information.

### Step 2: Understand the Business Context

Ask these questions:

1. **What problem is this solving?**
   - Who experiences the problem?
   - What's the impact of not solving it?
   - Why is it being solved now?

2. **What does success look like?**
   - How will we know this is done?
   - What can the user do after that they couldn't before?
   - Are there metrics to track?

3. **What are the constraints?**
   - Backward compatibility requirements
   - Performance requirements
   - Security considerations
   - Dependencies on other work

### Step 3: Explore the Codebase

Gather technical context:

```
Explore the codebase to understand:
1. Which packages/modules are relevant to [FEATURE]?
2. Are there similar features already implemented?
3. What patterns does the codebase use for [PATTERN_TYPE]?
4. Are there existing tests I should follow as examples?
```

### Step 4: Identify Knowledge Gaps

Before proceeding, list anything unclear:

- [ ] Requirements that seem ambiguous
- [ ] Technical decisions that need clarification
- [ ] Dependencies that aren't clear
- [ ] Edge cases that aren't addressed

### Step 5: Ask Clarifying Questions

If there are gaps, ask the user/stakeholder:

```
Before I proceed to acceptance criteria, I need clarification on:
1. [Question 1]
2. [Question 2]
...
```

**Do not proceed until gaps are resolved.**

## Output

A context summary document including:

```markdown
## Task Context: [ISSUE_ID] - [TITLE]

### Problem Statement
[What problem this solves and for whom]

### Business Context
- **Initiative**: [Parent initiative/project]
- **Priority**: [Priority level]
- **Dependencies**: [Related issues or external deps]

### Technical Context
- **Relevant Packages**: [List of Go packages involved]
- **Existing Patterns**: [Patterns to follow from codebase]
- **Similar Features**: [Reference implementations]

### Constraints
- [ ] [Constraint 1]
- [ ] [Constraint 2]

### Clarifications Received
- Q: [Question] → A: [Answer]

### Ready for Acceptance Criteria: Yes/No
```

## Checklist Before Proceeding

- [ ] Linear issue fully reviewed
- [ ] Business context understood
- [ ] Relevant code explored
- [ ] All ambiguities clarified
- [ ] Context summary documented

## Next Phase

→ [Acceptance Criteria](02-acceptance-criteria.md)

## Common Mistakes

### Rushing to Code
**Problem**: Starting implementation without understanding the full picture.
**Solution**: Force yourself through the context phase even when it "seems obvious."

### Assuming Requirements
**Problem**: Filling in gaps with assumptions instead of asking.
**Solution**: List unknowns explicitly and get answers before proceeding.

### Ignoring Existing Code
**Problem**: Implementing patterns that don't match the codebase.
**Solution**: Always explore similar existing features first.

## Example

### Linear Issue
```
ID: BACKEND-789
Title: Add rate limiting to public API endpoints
Description: We're seeing abuse on our public API. Need to add rate limiting.
Priority: High
Labels: security, api
```

### Context Gathering Output
```markdown
## Task Context: BACKEND-789 - Add rate limiting to public API endpoints

### Problem Statement
External users are abusing the public API, causing increased infrastructure
costs and degraded performance for legitimate users.

### Business Context
- **Initiative**: API Security Improvements Q1
- **Priority**: High (blocking other security work)
- **Dependencies**: None identified

### Technical Context
- **Relevant Packages**:
  - `internal/api/middleware/` - existing middleware patterns
  - `internal/api/handlers/` - public API handlers
- **Existing Patterns**:
  - Middleware chain in `internal/api/router.go`
  - Config-driven middleware in `internal/config/`
- **Similar Features**:
  - Auth middleware at `internal/api/middleware/auth.go`

### Constraints
- [ ] Must not break existing API clients
- [ ] Rate limits should be configurable per endpoint
- [ ] Need Redis for distributed rate limiting (multi-instance)
- [ ] Must return standard 429 response with Retry-After header

### Clarifications Received
- Q: What rate limits? → A: 100 req/min for unauthenticated, 1000 req/min for authenticated
- Q: Per user or per IP? → A: Per IP for unauthenticated, per user for authenticated
- Q: Which endpoints? → A: All endpoints under /api/v1/public/

### Ready for Acceptance Criteria: Yes
```
