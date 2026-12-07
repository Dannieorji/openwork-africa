# Proposed Architecture

This is a design proposal, not a description of an implemented system.

## MVP
A modular web application for small organisations, with an emphasis on secure financial workflows and shared audit infrastructure.

```mermaid
flowchart TD
  U[Authorised users] --> W[React web interface]
  W --> A[FastAPI service]
  A --> R[Authentication and authorisation]
  A --> E[Expense and approval module]
  A --> L[Audit event service]
  R --> D[(PostgreSQL)]
  E --> D
  L --> D
  A --> O[Optional local AI service]
```

## Proposed stack
React/TypeScript, Python/FastAPI, PostgreSQL, Docker Compose, OpenAPI and GitHub Actions. Kubernetes is an optional later-stage experiment, not a requirement for small deployments.

## Design principles
- Organisation-scoped records and server-side authorisation.
- Least privilege, secure defaults and explicit approval roles.
- Audit records with actor, action, time and resource identifiers; avoid unnecessary personal data.
- Data export, backup and documented restore procedures.
- Optional AI features with human review; no sensitive data sent to external models by default.
- Accessible interfaces and low-cost deployment.

## Validation
Test tenant isolation, permission boundaries, workflow state transitions, input validation, audit completeness and restore procedures before any pilot. No production security guarantees are asserted.
