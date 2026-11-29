# Resource Efficiency

The goal is to preserve useful work and avoid wasting model or tool limits. Optimize for total delivery cost—tokens, tool calls, elapsed time, and rework—not token count alone.

## Session startup
- Start with the active task and the root `AGENTS.md`. Read a current-state note only if one exists and is relevant.
- Follow the Skills index, then open only the Skill that matches the task. Do not preload every Skill, workflow, or reference document.
- Treat the active local checkout as canonical. Do not browse the Framework's GitHub repository, branches, pull requests, or commit history when the needed files are already present locally.
- Open architecture, workflow, and other documentation only when the task depends on it. Prefer a relevant section over a full-document reread.
- For a new game repository, use the framework instructions and Skills already copied into that workspace. Do not repeatedly rediscover or recopy the Framework during routine implementation.

## Task sizing
- Small, bounded change: inspect relevant files → implement → run a focused check → report.
- Medium change: inspect connected modules → write a short plan → implement → verify integration.
- Large or consequential change: investigate options, explain trade-offs, and get approval for decisions that affect scope, architecture, important data, or release.
- Keep one task focused on one coherent outcome. Do not add speculative features or unrelated cleanup.
- Avoid repeated planning/status messages when no decision or new evidence is being added.

## Context and tools
- Do not resend information already available in the active context; summarize only the delta.
- Prefer targeted file reads, searches, and diffs over repository-wide dumps.
- Use one suitable tool or agent for a task. Parallelize only independent work; never run overlapping agents on the same files without a clear reason.
- Avoid repeated reviews, retries, or discovery calls that do not address a new risk or failure.
- Use local scripts and existing project tooling for repeatable checks where practical.
- Use a cheaper/faster model for routine reversible work when it is adequate; reserve deeper reasoning for architecture, difficult debugging, security, and high-impact decisions.
- Do not install tools, models, plugins, or dependencies without a concrete benefit and approval where the change is consequential.

## Reuse validated setup
- Perform environment discovery when a tool is first configured, when its version/configuration changes, or when a failure indicates the setup may be stale.
- Record reusable non-secret setup facts in a local project/workstation note: integration method, approved workflow path, model identifier, relevant versions, and known constraints.
- On routine tasks, check that the known integration and workflow exist; do not repeatedly enumerate every installed model, node, plugin, or endpoint.
- After validating a workflow, reuse it as the starting point. Rebuild or broaden discovery only when it is missing, incompatible, or failing.
- Keep private machine paths, credentials, tokens, and sensitive endpoint details out of shared repositories.

## Measure actual value
For meaningful workflow changes, consider whether they improve delivery time, correctness, rework, or resource consumption. Remove steps that add overhead without measurable value.

For comparisons, keep the task, model, tools, settings, assets, and scope consistent. Separate one-time setup cost from routine task cost; do not charge workflow creation to only one side of an A/B test. If useful, compare three conditions:
1. No framework instructions.
2. Compact `AGENTS.md` only.
3. Full framework with only the Skills relevant to the task.

Record UI-reported usage and export counters separately when they use different definitions. Track input, output, cache reads, tool calls, elapsed time, and output quality independently. Do not treat cached tokens as equivalent to fresh input tokens or assume every provider reports usage the same way.

## Important distinction
ChatGPT subscription limits and OpenCode/provider/model limits are separate. The framework cannot increase a provider's quota or guarantee a particular plan's capacity. It can reduce avoidable consumption through focused context, task sizing, model selection, local checks, and reusable handoffs.
