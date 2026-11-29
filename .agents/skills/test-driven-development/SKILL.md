---
name: test-driven-development
description: Use for behavior-changing features and bug fixes when an automated test can meaningfully express the expected behavior
---

# Test-Driven Development

Adapted for Наша студия from obra/superpowers. See `../THIRD_PARTY_NOTICES.md`.

## When to use
Use for gameplay logic, data transformations, APIs, and bug fixes where a repeatable automated test is practical.

Do not force TDD onto purely visual asset work, one-off prototypes, documentation, or configuration changes with no meaningful test. Choose a suitable manual or automated check instead.

## Red-Green-Refactor
1. **RED — specify behavior.** Write one focused test for the expected behavior.
2. **Prove RED.** Run it and confirm it fails for the intended reason, not because the test itself is broken.
3. **GREEN — minimal implementation.** Make the smallest change that satisfies the test.
4. **Prove GREEN.** Run the focused test, then the relevant project test suite.
5. **REFACTOR.** Improve clarity without changing behavior; keep checks passing.

## Test quality
- Test observable behavior, not incidental implementation details.
- Prefer one behavior per test and clear names.
- Avoid mocks unless a real dependency is impractical to exercise.
- Include edge cases that matter to the feature, not speculative test matrices.

## Roblox / Luau note
Use the project's available test setup (for example, its established Luau test framework). If no practical automated environment exists, document the limitation and use a repeatable Studio/manual verification checklist. Do not install a test framework into every project by default.

## Exceptions
For throwaway experiments, generated code, or configuration-only changes, use judgment and state the alternative verification method.
