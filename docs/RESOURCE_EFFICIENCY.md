# Resource Efficiency

The goal is to preserve useful work and avoid wasting model or tool limits.

## Operating rules
- Do not reread large documents when a short index or relevant section is enough.
- Do not send the same context repeatedly; link to canonical files and summarize deltas.
- Load Skills only when the task matches their purpose.
- Prefer targeted file search and small diffs over dumping whole repositories into context.
- Split unrelated work into separate tasks/sessions; carry forward a compact handoff.
- Use fast/low-cost models for routine, reversible work when quality is sufficient.
- Reserve stronger models and deeper analysis for architecture, difficult debugging, security-sensitive changes, and high-impact decisions.
- Use local tools and deterministic scripts for repetitive checks when practical.
- Avoid unnecessary agent loops, repeated reviews, parallel agents on overlapping files, and speculative research.
- Do not install tools or dependencies without a concrete benefit.

## Measure actual value
For meaningful workflow changes, consider whether they improve delivery time, correctness, rework, or resource consumption. Remove steps that add overhead without measurable value.

## Important distinction
ChatGPT subscription limits and OpenCode/provider/model limits are separate. The framework cannot increase a provider's quota or guarantee a particular plan's capacity. It can reduce avoidable consumption through focused context, task sizing, model selection, local checks, and reusable handoffs.
