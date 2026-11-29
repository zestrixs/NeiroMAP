---
name: writing-plans
description: Use before implementation when a task is genuinely large, cross-cutting, risky, or has several dependent steps
---

# Writing Plans

Adapted for Наша студия from obra/superpowers. See `../THIRD_PARTY_NOTICES.md`.

## When to use
Create a plan when a task has multiple components, meaningful dependencies, architectural impact, or costly failure modes. Do not plan tiny fixes or straightforward isolated changes; just do them.

## Plan format
Keep the plan short enough to use. Include:

1. **Goal** — one sentence describing the outcome.
2. **Scope** — systems/files likely to change and explicit non-goals.
3. **Approach** — the main implementation idea and important constraints.
4. **Steps** — ordered, independently checkable chunks.
5. **Verification** — how each important behavior will be tested or inspected.
6. **Risks / decisions** — unresolved questions or decisions requiring owner approval.

For code tasks, name known files, interfaces, and test targets. Avoid inventing paths or signatures before inspecting the repository.

## Quality check
- Every requirement maps to a step or is explicitly out of scope.
- Steps are small enough to review but not artificially split.
- Dependencies and interface assumptions are clear.
- The plan is shorter than a transcript of the implementation.
- Distinguish confirmed requirements from assumptions.

## Handoff
For a consequential change, present the concise plan and wait for approval before implementation. For routine work already authorized by the user, proceed without an unnecessary approval loop.
