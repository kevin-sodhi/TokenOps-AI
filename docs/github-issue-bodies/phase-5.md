# Phase 5: Prompt Optimization, Caching, And Quality Evaluation

## Purpose

Add the capabilities that make TokenOps more than a router: reduce prompt size, avoid repeated calls, and verify response quality.

## Estimated Time

5-8 days.

## Deliverables

- Prompt optimizer.
- Exact-match Redis cache or local cache abstraction.
- Basic quality evaluator.
- Retry policy for low-quality responses.
- Optimization and evaluation records.

## Tasks

- [ ] Implement simple prompt optimizer that removes duplicate whitespace, repeated instructions, and unnecessary formatting.
- [ ] Track before and after prompt token estimates.
- [ ] Add exact-match cache key generation.
- [ ] Add Redis integration or cache interface with local fallback.
- [ ] Return cached response when exact request repeats.
- [ ] Implement basic quality evaluator with initial rule-based scoring.
- [ ] Add quality threshold configuration.
- [ ] Retry with stronger model if quality score is below threshold.
- [ ] Store cache hit, optimization actions, quality score, and retry count.
- [ ] Add tests for optimization, caching, quality scoring, and retry behavior.

## Proof Requirements

- Long or repetitive prompts show reduced estimated input tokens.
- Repeated requests produce a cache hit.
- Low-quality responses can trigger a stronger-model retry.
- Request trace shows optimization actions and quality score.

## Acceptance Criteria

- [ ] Optimizer records before and after token estimates.
- [ ] Exact repeated request can return from cache.
- [ ] Quality score is included in response and storage.
- [ ] Retry count is tracked.
- [ ] Tests pass for optimizer, cache, evaluator, and retry logic.

