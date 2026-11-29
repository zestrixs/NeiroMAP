---
name: verification-before-completion
description: Use before claiming a task, fix, build, or test is complete; verify the result with fresh evidence
---

# Verification Before Completion

Adapted for Наша студия from obra/superpowers. See `../THIRD_PARTY_NOTICES.md`.

## Core rule
Never claim a check passed or a task is complete unless the relevant check was actually run and its result inspected.

## Workflow
1. **Define the claim.** What exactly are you about to say is complete?
2. **Choose evidence.** Identify the command, test, build, diff inspection, or manual check that can prove it.
3. **Run it now.** Use the full relevant check, not an old result or assumption.
4. **Read the result.** Check exit status, failures, warnings, and whether the output actually covers the claim.
5. **Report precisely.** Separate verified facts, checks not run, and remaining risks.

## Match evidence to claim
- "Tests pass" requires the relevant test command to finish with no failures.
- "Build succeeds" requires a successful build, not merely a clean linter.
- "Bug fixed" requires reproducing the original symptom and confirming it no longer occurs.
- "Requirements met" requires checking each requirement, not just seeing a plausible diff.
- "Files changed" can be verified from the Git diff; it does not prove runtime behavior.

## If verification is unavailable
Say so plainly. Describe what was inspected and what still needs to be checked. Never turn "looks right" or another tool's success message into proof.

## Keep it proportional
Run the narrowest meaningful checks for small changes and broader checks for high-impact changes. Do not invent test infrastructure just to satisfy this skill.
