# MVP implementation backlog

| Stage | Deliverable | Status |
|---|---|---|
| 0 | Interactive interface prototype and scope | Initial design committed |
| 1 | React/TypeScript project and FastAPI service | Pending |
| 2 | PostgreSQL schema, migrations and organisation membership | Pending |
| 3 | Auth and role-based access enforcement | Pending |
| 4 | Expense request/approval API with transaction-safe audit events | Pending |
| 5 | Frontend/API integration, error handling and accessibility | Pending |
| 6 | Automated tests, CI, Docker and deployment documentation | Pending |
| 7 | Security review and consenting pilot validation | Pending |

## Initial data model
Organisation, user, membership (role), expense request (amount_minor, currency, requester, status), approval assignment, decision and audit event. Include tenant identifiers in all relevant constraints and queries. No real data during development.

## Deferred
Payroll, accounting integrations, workforce management, mobile apps, local AI assistance, Kubernetes and external payments. These are not needed to validate the first secure workflow.

## Release gate
No pilot use until access boundaries, backups, audit integrity, dependency risks and deployment instructions have been tested. No adoption claims until measured.
