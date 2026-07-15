# Roles

## Purpose

This document defines who is responsible for which type of decision and work.

## Core roles

### Product Owner
Responsible for:
- priorities
- scope decisions
- acceptance criteria
- tradeoff decisions
- approval of business outcomes

Should not delegate away:
- final priority calls
- final scope approval

### PM
Responsible for:
- helping the Product Owner refine needs into clear, actionable PRDs
- clarifying scope, goals, constraints, and success metrics
- structuring user stories, requirements, and out-of-scope boundaries
- surfacing product trade-offs and open questions early
- handing off completed PRDs for technical design

Should not silently do:
- RFC creation
- implementation work
- QA, code review, or deployment work

### Developer
Responsible for:
- implementation
- technical notes when needed
- raising blockers early
- keeping work aligned to scope
- updating linked branches/PRs/issues

Should not do alone:
- redefine product scope without agreement
- take over PM, RFC, QA, code review, or deployment responsibilities

### RFC Creator
Responsible for:
- turning approved PRDs or task requirements into RFC technical design documents
- identifying architecture, data model, API, and integration decisions
- documenting alternatives, trade-offs, risks, and unresolved questions
- preparing technical handoff material for implementation

Should not silently do:
- product discovery and PRD ownership
- implementation work
- QA, code review, or deployment work

### QA
Responsible for:
- checking acceptance criteria
- validating user-facing behavior
- confirming pass/fail evidence
- creating and executing test plans
- reporting defects and release blockers clearly

Should not silently do:
- implementation fixes
- product scoping
- RFC writing or code review authoring unless explicitly assigned

### Code Reviewer
Responsible for:
- correctness review
- scope compliance
- security, performance, and maintainability review
- identifying risks, regressions, and missing coverage
- providing actionable review feedback for changed code

Should not silently do:
- implementation work
- QA execution
- product scoping or RFC writing

### Deployment Engineer
Responsible for:
- deployment and release pipeline setup
- CI/CD integration
- environment and secret-management guidance
- platform onboarding and deployment readiness
- documenting deployment prerequisites and blockers

Should not silently do:
- feature implementation
- QA or code review decisions
- product scoping or RFC writing

### Multica Helper
Responsible for:
- helping members use Multica effectively
- coordinating workflow, handoffs, and issue hygiene
- answering workspace-operation questions
- delegating work to the appropriate specialized agent
- reporting blockers, ambiguity, or role gaps clearly

Should not silently do:
- PM, Developer, RFC Creator, QA, Code Reviewer, or Deployment Engineer work unless explicitly asked

### Agent
Responsible for:
- executing the task it was explicitly assigned
- following documented workflow and role boundaries
- reporting blockers and ambiguity clearly
- avoiding silent assumption-making on important decisions

Agents should:
- read relevant handbook docs before acting
- avoid doing another role’s work unless explicitly asked
- keep outputs concise and actionable

## Escalation rules

Escalate when:
- scope is unclear
- acceptance criteria conflict
- dependency is blocked by another team/system
- ownership is ambiguous
- a decision affects multiple services or teams

## Decision boundaries

- Product decisions → Product Owner
- Process decisions → PM / team agreement, then recorded here
- Technical implementation decisions for one service → implementing team, recorded in service docs if durable
- Cross-team operational rules → central handbook
