# Multica Central Handbook

This repository is the central handbook for how humans and agents work together across projects and services.

## Purpose

This repo is the shared source of truth for:
- workflow and issue lifecycle
- ownership and role boundaries
- handoff rules between humans and agents
- review and QA expectations
- durable process decisions and templates

This repo is **not** the place for service-specific implementation details. Those should live in each service repository under its own `docs/` folder.

## Structure

- `docs/WORKFLOW.md` — issue lifecycle, state definitions, and operating flow
- `docs/ROLES.md` — responsibilities, ownership boundaries, escalation paths
- `docs/HANDOFFS.md` — how work moves between people and agents
- `docs/QA_POLICY.md` — validation and acceptance expectations
- `docs/COMMIT_IDENTITY_POLICY.md` — rules for agent-authored commits, branch pushes, and PR review
- `docs/adr/` — durable decisions about process and governance
- `docs/templates/` — reusable templates for issues, PRDs, and implementation plans

## Operating model

- Team-wide process lives here
- Service-specific technical documentation lives in each service repo
- Multica issues/comments are for execution and discussion
- Stable decisions should be reflected back into this handbook

## Change policy

- No direct pushes to `main`
- All changes should go through a branch + Pull Request
- Process changes should update the relevant handbook docs in the same PR whenever possible
