# Rails SaaS Architecture Workspace

This repository contains two top-level documents that guide AI coding agents building multi-tenant Rails SaaS applications:

- `architecture.md`: the canonical architecture playbook.
- `AGENTS.md`: operational rules for agents (planning, execution, and peer review).

## Purpose

These documents exist so any coding agent—even without access to the original Fizzy or Campfire repositories—can implement features that meet the standards used by 37signals/Basecamp:

- Multi-tenant, slug-based Rails architecture with UUIDv7 primary keys.
- Hotwire-first UI using Shadcn components and strict accessibility rules.
- Strong RBAC, subscription lifecycle management, verified communications, and security posture.
- Comprehensive testing (unit, controller, job, system) and CI expectations.
- DHH-style minimalism, documentation, and peer review.

## File Overview

### architecture.md
Offers end-to-end guidance for building a multi-tenant Rails SaaS:

- Core principles (monolithic Rails, Hotwire, Solid Queue, multi-tenancy).
- Tenant context handling (middleware, CurrentAttributes, background jobs, ActionCable).
- Domain modeling patterns (accounts, identities, users, events, subscriptions).
- Authentication, RBAC, and authorization best practices.
- Collaboration features, subscription lifecycle, pricing model expectations.
- UI/UX standards, Hotwire decision tree, Shadcn component reuse, accessibility.
- Background jobs, real-time notifications, search, attachments.
- Database evolution (UUIDv7 everywhere), security, testing, workflow, deployment.
- Implementation playbook that every agent must follow.

### AGENTS.md
Defines the operational rules for coding agents:

- Mandatory pre-flight (read architecture guide, summarize, invoke planning subagent).
- Working rules (generators, security scans, secret handling).
- Completion criteria (tests + security scans required; extend docs if gaps exist).
- Peer review protocol where a “DHH voice” reviewer enforces architecture compliance.

## How to Use

1. Before coding, read `architecture.md` in full, then create a plan via the planner subagent referencing relevant sections.
2. Implement features by following the playbook (tenancy, UI, RBAC, subscriptions, testing, etc.).
3. Update `architecture.md` if you introduce new conventions or infrastructure.
4. Submit work for review: a dedicated reviewer must re-read `architecture.md`, evaluate the diff using the DHH voice checklist, and cite sections in their approval/rejection.

These steps ensure any new Rails project (or feature) adheres to the same high bar, even without the original codebases.
