# Phase 4: Persistence, Analytics, And Request Traceability

## Purpose

Store every request and decision so the project can prove what happened after each LLM call.

## Estimated Time

4-6 days.

## Deliverables

- Database models.
- Local SQLite development storage or PostgreSQL setup.
- Request analytics table.
- Routing decision history.
- Request detail endpoint.
- Analytics summary endpoints.

## Tasks

- [ ] Add SQLAlchemy or SQLModel.
- [ ] Start with SQLite for local speed or PostgreSQL if Docker Compose is ready.
- [ ] Define request analytics schema.
- [ ] Store request ID, timestamp, user ID, team ID, task type, complexity, selected model, baseline model, token counts, costs, savings, latency, and status.
- [ ] Store routing reason and optimization actions.
- [ ] Add `GET /v1/requests`.
- [ ] Add `GET /v1/requests/{request_id}`.
- [ ] Add `GET /v1/analytics/overview`.
- [ ] Add database tests.

## Proof Requirements

- Every API call leaves a database record.
- A reviewer can inspect request traces and see model choice, cost, savings, and reason.
- Dashboard can later use the analytics endpoints without direct database access.

## Acceptance Criteria

- [ ] Request analytics are written after each request.
- [ ] Request history endpoint returns stored requests.
- [ ] Request detail endpoint returns a full trace.
- [ ] Overview endpoint returns total requests, cost, savings, and average quality placeholder.
- [ ] Database tests pass.

