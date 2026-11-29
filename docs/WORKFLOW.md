# Lightweight Development Workflow

Use the smallest workflow appropriate to the task.

## 1. Classify
- **Small:** text, configuration, isolated bug, small UI or gameplay change.
- **Medium:** a feature touching a few connected modules.
- **Large:** architecture, core loop, persistence, networking, major visual direction, or product scope.

## 2. Execute
- Small: inspect → change → check → report.
- Medium: inspect relevant modules → concise plan → implement → test integration → report.
- Large: investigate → present options and trade-offs → get approval for consequential decisions → implement in milestones → validate.

Do not turn every task into a formal planning exercise. One task should normally represent one coherent outcome.

## 3. Quality checks
Choose checks that match the change:
- Static/code checks where available.
- Focused functional tests or reproducible manual test steps.
- Integration checks when multiple systems interact.
- Visual comparison against an approved reference when UI/art changes.
- Performance checks for changes likely to affect runtime cost.

Do not add test infrastructure before the project needs it. Prefer existing engine/platform tooling.

## 4. Completion report
Keep reports short:
- Result.
- Files/systems changed.
- Checks actually performed and their outcome.
- Known limitations or follow-up work.
- Commit or pull request reference, if applicable.

## 5. Checkpoints and rollback
Use Git checkpoints before risky or broad changes. Keep changes small and reviewable. Prefer revertable commits; do not rewrite shared history or discard user work.

## Approval boundary
Routine implementation choices are delegated to the agent. Ask the user before changing the game's concept, core loop, approved visual direction, major architecture, important data, access/security settings, or publishing/releasing.
