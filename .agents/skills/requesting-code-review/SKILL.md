---
name: requesting-code-review
description: Use after a substantial feature, risky change, bug fix with broad impact, or before merging to catch requirement and quality issues.
---

# Requesting code review

Use review to catch defects before they spread. Do not request a separate review for every typo or trivial change.

## When

- After a substantial feature or cross-system change.
- After a high-risk bug fix, especially around persistence, networking, permissions, or security.
- Before merging a meaningful change.
- When a fresh perspective is likely to resolve uncertainty.

## How

1. Give the reviewer the task requirements, concise implementation summary, changed-file list, and exact diff or commit range.
2. Do not send the entire chat history. Include only context needed to judge the change.
3. Ask the reviewer to check:
   - Does the change satisfy the request without adding unrequested behavior?
   - Are edge cases, errors, permissions, and trust boundaries handled?
   - Are tests meaningful and is there evidence they pass?
   - Does it fit existing architecture and avoid unnecessary complexity?
4. Classify findings as **Critical**, **Important**, or **Minor**, with file/line evidence.
5. Fix Critical and Important findings before proceeding. Re-check the fix.

If a subagent or independent reviewer is unavailable, perform a separate review pass against the same checklist. Do not pretend an independent review occurred.

## Resource discipline

Prefer one focused review of the actual diff over repeated broad reviews. A review should receive the smallest sufficient context, not a transcript of the session.
