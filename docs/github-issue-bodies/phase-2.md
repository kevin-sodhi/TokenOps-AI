# Phase 2: Request Analyzer And Routing Engine

## Purpose

Add the first intelligence layer: classify requests and choose the model tier that should handle them.

## Estimated Time

3-5 days.

## Deliverables

- Rule-based request analyzer.
- Model routing configuration.
- Routing decision object.
- Unit tests for classification and routing.
- Routing explanation included in API response.

## Tasks

- [ ] Define task categories: FAQ, summarization, code, extraction, reasoning, creative, unknown.
- [ ] Define complexity levels: simple, standard, complex.
- [ ] Implement rule-based analyzer using prompt length, keywords, message count, and task hints.
- [ ] Create routing tiers: economy, standard, premium.
- [ ] Map categories and complexity levels to model tiers.
- [ ] Add baseline model configuration.
- [ ] Return `selected_model`, `selected_tier`, and `routing_reason`.
- [ ] Add tests for simple, standard, complex, code, and long-context requests.

## Proof Requirements

- The same endpoint should route different prompts to different model tiers.
- The response should explain why a model was selected.
- Recruiters should be able to inspect deterministic tests proving the routing logic.

## Acceptance Criteria

- [ ] Simple requests route to economy tier.
- [ ] Complex reasoning requests route to premium tier.
- [ ] Code/debugging requests route to standard or premium tier.
- [ ] Long prompts are detected as high token risk.
- [ ] Routing reason is returned in every API response.
- [ ] Unit tests pass.

