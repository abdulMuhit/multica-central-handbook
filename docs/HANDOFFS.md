# Handoffs

## Purpose

This document defines the minimum information required when one human or agent hands work to another.

## Handoff rule

No handoff should rely on unstated context if that context is necessary to continue the work.

## Minimum handoff format

Every handoff should include:
- current status
- target outcome
- what has already been done
- what remains
- blockers or risks
- links to relevant issue, PR, branch, or docs
- who owns the next action

## Human → Agent handoff

Should include:
- exact task request
- constraints
- expected output
- any do-not-do rules
- links to the issue/context

## Agent → Human handoff

Should include:
- concise result summary
- what decision is needed
- what the human should review
- blocker or risk if any
- exact next action

## Agent → Agent handoff

Should include:
- scope of delegated task
- expected deliverable
- dependencies
- acceptance signal for completion

Agents must avoid:
- vague delegation
- delegating without a clear owner
- repeating work that another agent already owns

## When to create a follow-up issue

Create a follow-up issue when:
- remaining work is independently actionable
- the next owner is different
- the remaining work should be tracked separately
- the current issue would become too broad

## Good handoff example

- Status: implementation draft complete
- Outcome: review and approve initial workflow docs
- Done: created workflow, roles, and handoff docs
- Remaining: review wording, merge PR, create service-level doc standard
- Risks: role definitions may need adjustment after first week of use
- Links: issue, PR, repo branch
- Next owner: Product Owner / reviewer
