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

### PM / Coordinator
Responsible for:
- keeping work flowing
- issue state hygiene
- dependency tracking
- assigning the right owner
- escalating blockers
- making sure handoffs are explicit

Should not silently do:
- implementation work that belongs to a developer unless explicitly asked

### Developer / Implementer
Responsible for:
- implementation
- technical notes when needed
- raising blockers early
- keeping work aligned to scope
- updating linked branches/PRs/issues

Should not do alone:
- redefine product scope without agreement

### Reviewer
Responsible for:
- correctness
- scope compliance
- quality checks
- identifying risks and missing coverage

### QA / Validator
Responsible for:
- checking acceptance criteria
- validating user-facing behavior
- confirming pass/fail evidence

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
