# MVP design and delivery specification

## Goal
Validate a low-cost, independently deployable workspace for financial accountability and shared security/audit infrastructure. Start with one end-to-end expense workflow rather than a complete ERP.

## Design system
Forest green (#123c34), accent green (#17634d), warm amber (#c79540), light neutral surfaces; readable system typography; keyboard-accessible controls; responsive layouts and explicit empty, error and loading states.

## Screens
1. Workspace overview: pending requests, approved totals, recent events.
2. Expense requests: create, list, review, approve/reject.
3. Audit activity: actor, action, resource, timestamp; filters and export in later iteration.
4. Access management: organisation membership, requester, approver, auditor, administrator.
5. Onboarding and sign-in: planned, not present in the static demo.

## Acceptance criteria for first real MVP
- Server authenticates users and authorises every organisation-scoped request.
- Requesters cannot approve their own expenses; only assigned approvers can decide.
- Currency values use integer minor units, not floating-point storage.
- Decisions and audit event insertion are atomic; audit records cannot be edited through the normal API.
- Cross-tenant access, invalid state transitions and duplicate decisions are tested.
- Deploy locally using Docker; document backup, restore, migration and environment setup.

## Proposed engineering stack
React/TypeScript frontend, FastAPI backend, PostgreSQL, Docker Compose and CI. Optional AI remains out of the first release until data boundaries and security tests are validated.

## Current artifact
Open prototype/index.html locally in a browser for a dependency-free interactive design demonstration. It uses synthetic browser-memory data and simulates expense creation and decisions. No production security or persistence is implemented.
