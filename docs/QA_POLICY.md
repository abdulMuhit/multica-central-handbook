# QA Policy

## Purpose

This document defines the minimum validation expectations before work is accepted.

## Principles

- Validation should match the risk of the change
- Acceptance criteria should be testable
- Evidence should be proportional, not excessive

## Minimum expectations

Before work is marked done:
- acceptance criteria have been checked
- obvious regressions have been considered
- reviewer or owner has enough evidence to approve

## Types of validation

### Process/documentation changes
Examples:
- workflow docs
- role definitions
- templates

Minimum validation:
- wording is clear
- no contradictions with other handbook docs
- ownership is explicit
- next user can apply the rule without guessing intent

### Service/code changes
These belong in service repos, but should generally include:
- functional verification
- regression consideration
- deployment/release checks when applicable

## Evidence examples

Acceptable evidence may include:
- PR review notes
- screenshots
- test results
- checklist completion
- explicit owner approval

## Failure handling

If validation fails:
- do not mark as done
- return to `in_progress` or `blocked`
- record what failed and what is needed next
