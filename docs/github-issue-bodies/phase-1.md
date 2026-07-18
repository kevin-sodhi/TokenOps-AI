# Phase 1: Backend Foundation And FastAPI Service

## Purpose

Build the backend service that applications will call instead of calling the LLM provider directly.

## Estimated Time

3-5 days.

## Deliverables

- Python backend project.
- FastAPI application.
- Health check endpoint.
- Main TokenOps gateway endpoint.
- Typed request and response schemas.
- Basic test setup.

## Tasks

- [ ] Create backend Python package structure.
- [ ] Add FastAPI, Pydantic, Uvicorn, pytest, and development tooling.
- [ ] Create `GET /health`.
- [ ] Create `POST /v1/optimize-and-run`.
- [ ] Define request schema with `user_id`, `team_id`, `messages`, `metadata`, and optional policy preferences.
- [ ] Define response schema with `response`, `request_id`, `selected_model`, `routing_reason`, token fields, cost fields, and quality fields.
- [ ] Add app configuration loader.
- [ ] Add basic API tests.
- [ ] Add local run instructions.

## Proof Requirements

- A sample application or curl request can call TokenOps.
- The API returns a structured response even before real LLM routing is complete.
- Tests prove the API shape is stable.

## Acceptance Criteria

- [ ] FastAPI app starts locally.
- [ ] `GET /health` returns OK.
- [ ] `POST /v1/optimize-and-run` accepts valid payloads.
- [ ] Invalid payloads return clear validation errors.
- [ ] API tests pass.

