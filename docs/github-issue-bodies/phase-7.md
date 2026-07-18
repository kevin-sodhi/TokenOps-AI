# Phase 7: Demo Proof Package For Recruiters And Reviewers

## Purpose

Create a clean demo flow that proves the project works even when someone only has a few minutes to review it.

## Estimated Time

2-4 days.

## Deliverables

- Demo script.
- Sample request set.
- Seed/demo data option.
- Screenshots or short screen recording plan.
- Recruiter-facing README section.

## Tasks

- [ ] Create `scripts/demo_requests.py` or equivalent.
- [ ] Include sample prompts: simple FAQ, summarization, code/debugging, long prompt, repeated request.
- [ ] Print selected model, baseline model, cost, savings, quality score, cache hit, and request ID for each prompt.
- [ ] Add instructions for running backend, frontend, and demo script.
- [ ] Add demo proof section to README.
- [ ] Capture dashboard screenshots after demo data is generated.
- [ ] Add a short explanation of how TokenOps sits between app and LLM.

## Proof Requirements

- A reviewer can run one script and see multiple routed LLM requests.
- The dashboard changes after demo requests are sent.
- The README explains the demo story clearly.

## Acceptance Criteria

- [ ] Demo script runs successfully.
- [ ] Demo script creates analytics records.
- [ ] Demo includes at least one cheap-model route, one stronger-model route, and one cache hit.
- [ ] README has a clear recruiter demo section.
- [ ] Screenshots or demo assets are available.

