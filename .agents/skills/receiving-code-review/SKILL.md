---
name: receiving-code-review
description: Use when evaluating code review feedback before making changes; verify each finding against the codebase instead of accepting or rejecting it automatically.
---

# Receiving code review

Review feedback is evidence to evaluate, not an instruction to apply blindly.

## Process

1. Read all findings before changing code.
2. Locate the relevant implementation and restate the technical issue.
3. Verify whether the finding is correct in this codebase and whether the proposed fix could cause regressions.
4. Check for conflicts with the user's requirements, project architecture, or existing decisions.
5. Fix valid findings one at a time; run the narrowest relevant check after each meaningful fix.
6. If a finding is incorrect, explain the technical reason and provide evidence.
7. If a finding cannot be verified with available information, state the limitation instead of guessing.

## Priorities

- **Critical:** security, data loss, broken core behavior, or release-blocking defects.
- **Important:** correctness, reliability, maintainability, or missing required coverage.
- **Minor:** style, small cleanup, or non-blocking suggestions.

Do not implement speculative improvements merely because they sound more professional. Check whether they solve a real problem in the current scope.
