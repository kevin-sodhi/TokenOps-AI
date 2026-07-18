# Phase 3: LLM Provider Integration And Cost Tracking

## Purpose

Connect the gateway to a real LLM provider and calculate token/cost metrics for each request.

## Estimated Time

3-5 days.

## Deliverables

- OpenAI provider service.
- Provider abstraction layer.
- Token usage extraction.
- Model pricing table.
- Cost calculation service.
- Baseline vs optimized cost comparison.

## Tasks

- [ ] Create provider interface for future multi-provider support.
- [ ] Implement OpenAI provider as the first provider.
- [ ] Add environment-based API key configuration.
- [ ] Execute selected model call from `POST /v1/optimize-and-run`.
- [ ] Extract input tokens, output tokens, and total tokens from provider response when available.
- [ ] Add fallback token estimation when provider usage data is unavailable.
- [ ] Create model pricing configuration.
- [ ] Calculate selected model cost.
- [ ] Calculate baseline model cost.
- [ ] Calculate estimated savings amount and percentage.
- [ ] Add tests for cost calculation.

## Proof Requirements

- A real prompt can travel from app request to TokenOps to OpenAI and back.
- The response includes selected model, token usage, cost, baseline cost, and savings.
- The same prompt can be compared against a baseline premium-model cost.

## Acceptance Criteria

- [ ] Real OpenAI call works with environment API key.
- [ ] API returns actual or estimated token usage.
- [ ] API returns estimated cost.
- [ ] API returns baseline cost.
- [ ] API returns savings percentage.
- [ ] Cost calculation tests pass.

