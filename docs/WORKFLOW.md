# Workflow

## Purpose

This document defines how work moves from idea to completion across humans and agents.

## Principles

- Keep issue states explicit
- Make ownership visible
- Require clear entry/exit criteria
- Keep discussion in Multica, keep stable rules in this repo
- Update the handbook when the team changes the process

## Standard lifecycle

### 1. Backlog
Purpose:
- Work is captured but not yet ready for execution

Owner:
- Product Owner / PM

Entry criteria:
- Problem or request has been recorded

Exit criteria:
- Scope is clarified enough to become actionable

Allowed next states:
- `todo`
- `cancelled`

### 2. Todo
Purpose:
- Work is ready to be picked up

Owner:
- PM / Coordinator

Entry criteria:
- Goal is clear
- Scope is bounded
- Acceptance criteria are defined
- Dependencies are known or called out

Exit criteria:
- Assignee starts work
- Or issue is returned for clarification

Allowed next states:
- `in_progress`
- `blocked`
- `backlog`
- `cancelled`

### 3. In Progress
Purpose:
- Work is actively being executed

Owner:
- Assigned developer / agent

Entry criteria:
- Assignee is clear
- Execution has started

Exit criteria:
- Deliverable is ready for review
- Or issue is blocked with a clear reason

Required artifacts:
- implementation notes if needed
- linked PR/branch when code/doc work exists
- blocker note if stuck

Allowed next states:
- `in_review`
- `blocked`
- `todo`

### 4. In Review
Purpose:
- Work is awaiting review, approval, or validation

Owner:
- Reviewer / approver

Entry criteria:
- Deliverable is complete enough for review
- Acceptance criteria can be checked

Exit criteria:
- Approved
- Changes requested
- Blocked by missing information

Allowed next states:
- `done`
- `in_progress`
- `blocked`

### 5. Blocked
Purpose:
- Work cannot continue until an external issue is resolved

Owner:
- Current assignee until reassigned

Entry criteria:
- There is a concrete blocker preventing progress

Exit criteria:
- Blocker is removed or workaround is agreed

Required artifacts:
- blocker reason
- owner of unblock if known
- next action if known

Allowed next states:
- `todo`
- `in_progress`
- `cancelled`

### 6. Done
Purpose:
- Work is accepted and complete

Owner:
- Product Owner / reviewer / approver

Entry criteria:
- Acceptance criteria satisfied
- Required review completed
- Documentation updated if needed

Exit criteria:
- none

Allowed next states:
- reopened by creating a new follow-up issue or moving back only if explicitly needed

### 7. Cancelled
Purpose:
- Work is intentionally stopped or no longer relevant

Owner:
- Product Owner / PM

Entry criteria:
- Explicit decision to stop the work

Exit criteria:
- none

Allowed next states:
- none by default

## Expected operating flow

1. Capture work in Multica
2. Refine until acceptance criteria are clear
3. Move to `todo`
4. Assignee executes in `in_progress`
5. Reviewer validates in `in_review`
6. Close in `done`
7. If process changed, update this handbook

## Required minimum before execution

Before work starts, every issue should ideally have:
- problem statement
- desired outcome
- acceptance criteria
- owner
- dependencies or blockers if known

## Required minimum before closure

Before marking work done, ensure:
- agreed scope is completed
- review happened if required
- follow-up issues are created if needed
- handbook/service docs are updated if the change affects how the team works
