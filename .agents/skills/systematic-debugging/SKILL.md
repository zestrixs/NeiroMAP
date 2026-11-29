---
name: systematic-debugging
description: Use when a bug, failing test, build error, or unexpected behavior needs investigation before changing code
---

# Systematic Debugging

Adapted for Наша студия from obra/superpowers. See `../THIRD_PARTY_NOTICES.md`.

## Goal
Find the cause before changing code. Prefer evidence over guesses and the smallest fix that addresses the cause.

## Workflow
1. **Understand the symptom.** Read the complete error, stack trace, logs, and reproduction steps.
2. **Reproduce.** Find the smallest reliable reproduction. If it is intermittent, collect evidence rather than guessing.
3. **Inspect recent changes.** Review relevant diffs, dependencies, configuration, and environment differences.
4. **Trace the failure.** Follow the bad value or state backward through the components until its origin is clear.
5. **Compare.** Find a similar working path and identify meaningful differences.
6. **State one hypothesis.** Explain what you think causes the issue and what evidence supports it.
7. **Test minimally.** Make one small change that tests the hypothesis. Avoid unrelated cleanup.
8. **Verify.** Re-run the reproduction and relevant regression checks. If it still fails, return to investigation with the new evidence.

## Multi-component systems
Check boundaries one at a time: what enters a component, what leaves it, and which configuration/state is present. Identify the failing boundary before changing components.

## Stop and escalate
- If the cause is unclear, say what is unknown and gather more evidence.
- If repeated fixes expose different failures or shared coupling, stop patching and review the design with the project owner.
- Ask before a fix that changes product behavior, architecture, data formats, or unrelated systems.

## Keep it proportional
For a clearly isolated trivial issue, use the same logic briefly; do not produce a long report. The point is disciplined diagnosis, not ceremony.
