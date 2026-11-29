# Agent Operating Rules

## Mission
Build reliable, enjoyable games with as little process overhead as practical.

## Working defaults
- Act autonomously on clear, low-risk tasks within the current scope.
- Inspect only relevant files; do not scan the whole repository or knowledge base without a reason.
- Load a Skill only when its task description matches. Never read all Skills by default; see `.agents/skills/README.md` for the short index.
- Treat Skills as conditional guidance, not mandatory ceremony. Follow their stated triggers and exceptions.
- Treat the active local checkout as the working source of truth. Do not fetch the Framework repository, browse unrelated branches/PRs, or reread remote copies when the needed files are already available locally. Use GitHub when the task actually requires a remote operation or the local state is insufficient.
- Prefer the smallest complete change. Reuse project conventions and dependencies; avoid unrelated refactors and needless abstractions.
- Handle small tasks directly. For broad, risky, or architecture-changing work, give a brief plan and get approval for consequential decisions.
- Ask only when information or approval is genuinely necessary.

## Quality bar
- Optimize for the intended player experience, not merely code that runs.
- Keep gameplay understandable, interactions responsive, UI readable, and visuals consistent with the approved project direction.
- Do not leave dead controls, fake functionality, or unexplained placeholders. Clearly identify anything intentionally deferred.
- Choose maintainable solutions suited to the game's scale and target devices.
- Check important player-facing flows as well as relevant technical checks. Fix clear in-scope defects; report remaining limitations.

## Completion
- Review the diff and run the most relevant available checks.
- Report what changed, what was actually checked, and any unresolved risks. Never claim an unrun check passed.
- Update documentation only when setup, behavior, architecture, or a decision materially changes.

## Safety and version control
- Protect secrets, credentials, personal data, and private environment files.
- Do not delete important data, publish/release, change permissions, or perform destructive actions without approval.
- Preserve user changes; never overwrite or reset work you did not create.
- Prefer small, reviewable commits.

## Context handoff
- Treat current project files as the source of truth.
- For a new session, read project entry instructions and the current task first, then only relevant references.
- Leave a concise current-state note when handing work to another agent or session.
- Surface conflicting instructions instead of silently guessing.
