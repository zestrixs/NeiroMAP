# NeiroMAP — AI Game Development Framework

A lightweight, reusable foundation for building games with AI coding agents. It provides shared project rules, focused development workflows, and reusable Skills without locking the studio to one AI provider, model, editor, or game engine.

> **Current scope:** this repository contains the shared framework. It is not a game project, does not install OpenCode or other tools, and does not automatically connect separate game repositories.

## Quick start

### 1. Get the framework

Clone the repository:

```bash
git clone https://github.com/zestrixs/NeiroMAP.git
cd NeiroMAP
```

If you are reviewing an unmerged version, check out the relevant branch or pull request explicitly. The default branch may not contain the latest proposal yet.

### 2. Open the repository in OpenCode

Install and configure [OpenCode](https://opencode.ai/) separately, then start it from the framework's root directory:

```bash
opencode
```

OpenCode reads the root `AGENTS.md` as project instructions and discovers Skills in `.agents/skills/<skill-name>/SKILL.md`. No additional package installation or build step is required for this framework.

Other coding agents can use the same files if they support `AGENTS.md` and the Agent Skills layout. Their discovery behavior may differ; check the documentation for your chosen agent.

### 3. Check that the framework is active

In a new agent session, ask:

> Read the repository instructions. Briefly summarize the working rules and list the Skills available to you. Do not change any files.

The agent should recognize the project rules and the Skills catalog. Skills are loaded only when relevant, not all at once.

### 4. Start with a small task

Try a bounded request, for example:

> Inspect the current repository and explain its structure. Do not modify files.

Then give the agent a real task. It should inspect relevant files, make the smallest complete change, run appropriate checks, and report what it actually verified.

## Operating modes

NeiroMAP separates clean model experiments from real game production:

- **Experimental Mode:** no NeiroMAP instructions, Skills, templates, workflows, project memory, or hidden project context. Use an isolated clean workspace and identical conditions when comparing models.
- **Production Mode:** use NeiroMAP instructions, relevant Skills, game-specific GDD and technical documentation, and appropriate quality checks to build the game. When a configured image-generation service is available, agents may use it for approved visual assets.

For a fair test of the Framework, compare the same model and task with and without NeiroMAP while keeping tools, settings, context package, and resource budget as consistent as possible. For a fair model comparison, keep the mode and conditions the same and change only the model.

A separate directory alone does not guarantee isolation: check parent folders, global agent instructions, Skills, memory, and connected knowledge sources. If isolation cannot be verified, label the run accordingly.

See [Operating Modes](docs/OPERATING_MODES.md) for the full rules and experiment protocol.

## Using the framework in a separate game project

Keep each game's code, assets, tests, and game-specific documentation in that game's own Git repository. This framework remains the shared source for reusable rules, workflows, and Skills.

For a game repository:

1. Copy the framework's root `AGENTS.md` into the game repository root.
2. Copy the `.agents/skills/` directory into the game repository root so the agent can discover the Skills.
3. Keep game-specific instructions in that repository's `AGENTS.md`. If it already exists, merge the relevant framework rules into it instead of replacing it.
4. Add game-specific setup, architecture, build, and test instructions. Do not copy framework-wide documentation into the game repository unless the project actually needs it.

Example layout:

```text
MyGame/
├── AGENTS.md
├── .agents/
│   └── skills/
│       ├── systematic-debugging/
│       ├── verification-before-completion/
│       └── ...
├── src/
├── assets/
└── ...
```

Open the game repository's root directory in your coding agent. Project instructions and project Skills are discovered relative to the active workspace.

**Updating the shared framework:** when this repository changes, review the updated `AGENTS.md` and Skill folders, then copy or merge the changes into each game repository deliberately. Avoid blindly replacing project-specific instructions or local Skill customizations.

## What's included

| Path | Purpose |
|---|---|
| `AGENTS.md` | Baseline operating rules for AI contributors |
| `.agents/skills/` | Reusable Skills, loaded only when relevant |
| `docs/ARCHITECTURE.md` | System boundaries and sources of truth |
| `docs/WORKFLOW.md` | Task-sized development and verification workflow |
| `docs/RESOURCE_EFFICIENCY.md` | Guidance for focused context and lower avoidable resource use |
| `docs/AI_ASSET_PIPELINE.md` | Optional workflow for generating game visuals through configured local image-generation tools such as ComfyUI |
| `templates/CURRENT_STATE.md` | Compact handoff template for continuing work across sessions |
| `.agents/skills/THIRD_PARTY_NOTICES.md` | Upstream sources, licenses, and adaptation notes |

Start with the [Skills catalog](.agents/skills/README.md) to see what is available and when each Skill applies. For optional local image generation through ComfyUI, see the [AI Asset Pipeline](docs/AI_ASSET_PIPELINE.md).

## How to work with it

- **Small tasks:** inspect → change → check → report.
- **Medium tasks:** inspect relevant areas → make a concise plan → implement → verify integration.
- **Large or consequential tasks:** investigate options and trade-offs first; get approval before changing product direction, core architecture, important data, or publishing.
- **Before completion:** review the change and run the most relevant available checks. Never report a check as passed unless it was actually run.
- **Keep context lean:** load only relevant documentation and Skills. Do not turn routine work into a heavyweight process.

The framework helps reduce avoidable context and tool usage; it cannot increase subscription quotas or guarantee lower provider costs.

## Design principles

- Tool-, model-, provider-, and engine-agnostic core.
- Game-specific code stays in game-specific repositories.
- Skills are conditional and loaded on demand.
- Small, reviewable changes with a rollback path.
- User approval for consequential or irreversible decisions.
- Documentation should preserve useful knowledge, not duplicate chat history.

## Status and limitations

This is an evolving foundation, not a finished all-in-one game-development platform. It does not currently provide an installer, automatic synchronization into game repositories, guaranteed access to Roblox Studio, automatic testing infrastructure, or a bundled image-generation service. ComfyUI and local image models are optional workstation capabilities and require a configured integration. Use the tools available in your environment and verify platform-specific details against current official documentation.

## Further reading

- [OpenCode instructions](https://opencode.ai/docs/instructions/)
- [OpenCode Skills](https://opencode.ai/docs/skills/)
- [Architecture](docs/ARCHITECTURE.md)
- [Development workflow](docs/WORKFLOW.md)
- [Resource efficiency](docs/RESOURCE_EFFICIENCY.md)
- [Skills catalog](.agents/skills/README.md)
