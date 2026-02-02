# Software Engineering Playbooks

A comprehensive system for solving software engineering problems using a structured, test-driven approach integrated with Linear.app.

## Overview

This playbook system provides a consistent workflow for implementing features, fixing bugs, and completing tasks from Linear. It emphasizes:

- **Context-first approach**: Understand the problem completely before writing code
- **Clear acceptance criteria**: Define what "done" looks like with testable criteria
- **Test-Driven Development**: Write tests first, then implement
- **Review gates**: Human review at each phase before proceeding

## Workflow Phases

```
┌─────────────────────────────────────────────────────────────────────┐
│  1. CONTEXT        │  2. ACCEPTANCE     │  3. PLANNING              │
│  GATHERING         │  CRITERIA          │                           │
│                    │                    │                           │
│  • Get Linear task │  • Define AC       │  • Create impl plan       │
│  • Understand scope│  • Specify tests   │  • Identify files         │
│  • Gather context  │  • Define edge     │  • Define approach        │
│                    │    cases           │  • USER REVIEW            │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│  4. TEST CREATION  │  5. IMPLEMENTATION                             │
│  (TDD)             │                                                │
│                    │                                                │
│  • Write unit tests│  • Implement code                              │
│  • Write integ.    │  • Run tests                                   │
│    tests           │  • Iterate until                               │
│  • USER REVIEW     │    green                                       │
└─────────────────────────────────────────────────────────────────────┘
```

## Quick Start

### 1. Set Up Linear Integration

Follow the [Linear MCP Setup Guide](setup/linear-mcp-setup.md) to connect Claude Code to your Linear workspace.

### 2. Start a Task

When you have a Linear task to implement, use the workflow skill:

```
/linear-task-workflow LIN-123
```

Or manually follow each phase:

1. [Context Gathering](workflows/01-context-gathering.md)
2. [Acceptance Criteria](workflows/02-acceptance-criteria.md)
3. [Planning](workflows/03-planning.md)
4. [Test Creation](workflows/04-test-creation.md)
5. [Implementation](workflows/05-implementation.md)

## Directory Structure

```
playbooks/
├── README.md                    # This file
├── setup/
│   └── linear-mcp-setup.md     # Linear MCP configuration
├── workflows/
│   ├── 01-context-gathering.md # Phase 1: Understanding the task
│   ├── 02-acceptance-criteria.md # Phase 2: Defining done
│   ├── 03-planning.md          # Phase 3: Implementation plan
│   ├── 04-test-creation.md     # Phase 4: TDD test writing
│   └── 05-implementation.md    # Phase 5: Code implementation
├── templates/
│   ├── acceptance-criteria.md  # AC document template
│   ├── implementation-plan.md  # Plan document template
│   └── test-specification.md   # Test spec template (Go)
└── skills/
    └── linear-task-workflow.md # Claude Code skill definition
```

## Key Principles

### 1. No Code Without Context
Never start implementing until you fully understand:
- What problem you're solving
- Why it needs to be solved
- What constraints exist
- What success looks like

### 2. Tests Define the Contract
Tests are not an afterthought—they ARE the specification. Writing tests first forces you to think through:
- Input/output contracts
- Edge cases
- Error handling
- Integration points

### 3. Plans Prevent Waste
A 10-minute planning phase can save hours of rework. Plans should answer:
- Which files need changes?
- What's the sequence of changes?
- Are there dependencies between changes?
- What could go wrong?

### 4. Human Gates Are Features
The workflow pauses for human review at critical points. This is intentional—it catches misunderstandings early when they're cheap to fix.

## Go-Specific Notes

This playbook system is optimized for Go development:

- Test templates use Go's `testing` package conventions
- Table-driven tests are the default pattern
- Integration tests use build tags (`//go:build integration`)
- Stress tests use `testing.B` benchmarks
- Mock generation assumes `mockgen` or similar

## Contributing

To improve these playbooks:

1. Identify a gap or improvement
2. Create a branch
3. Update the relevant playbook
4. Submit for review

The playbooks themselves should follow the same rigorous process they describe.
