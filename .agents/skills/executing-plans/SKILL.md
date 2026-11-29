---
name: executing-plans
description: Use when carrying out an approved multi-step implementation plan in the current session
---

# Executing Plans

Adapted for Наша студия from obra/superpowers. See `../THIRD_PARTY_NOTICES.md`.

## Before starting
- Confirm the plan is approved or the work is already authorized.
- Read the relevant specification and current project instructions.
- Inspect the working tree and preserve existing user changes.
- Identify the baseline commit and create a safe checkpoint/branch when appropriate.

## Execute
1. Work through the plan in order, adjusting only when repository evidence shows a step is wrong or incomplete.
2. Keep changes scoped to the current task. Do not add unrelated refactors.
3. For behavior changes, use the TDD skill when practical.
4. Run each step's stated checks and inspect the output before moving on.
5. If a plan conflicts with the specification or actual code, stop at the smallest affected point, explain the conflict, and revise the plan rather than silently improvising.
6. Keep a compact progress note for long tasks so another session can resume without rereading the entire chat.

## Review and finish
- Inspect the final diff for scope, regressions, and accidental files.
- Run the relevant final checks.
- Report completed steps, evidence, deviations, and remaining risks.
- Do not merge, publish, release, or perform destructive actions unless authorized.

## Cost discipline
Use one execution context by default. Do not spawn subagents, worktrees, elaborate ledgers, or extra review passes unless task risk and available tools justify the cost. The plan is a guide, not bureaucracy.
