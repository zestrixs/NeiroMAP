# Studio Architecture

## Goal
A lightweight, reusable system for building games across engines, AI providers, accounts, and coding agents. The system exists to accelerate game development, not become a project of its own.

## Layers
1. **Knowledge and coordination (Notion):** navigation, project briefs, design decisions, research, tasks, and media planning.
2. **Portable core (this repository):** concise shared rules, reusable workflows, templates, and validated Skills.
3. **Game repositories:** source code, assets, tests, game-specific documentation, and local instructions.
4. **Execution adapters:** tool-specific setup for ChatGPT, OpenCode, or future agents. Replaceable, never the source of core methodology.
5. **Session handoff:** a small current-state summary so work can continue without replaying chat history.

## Sources of truth
- Game code and technical implementation: that game's Git repository.
- Shared agent rules, templates, and reusable workflows: this repository.
- Product/design decisions and studio knowledge navigation: Notion, with links to relevant Git files.
- Current task state: the active task plus the project's current-state note when one is needed.
- Chat history is not durable project documentation.

## Portability
Keep core guidance tool-agnostic. Add an adapter only when a real tool requires a different format or integration. Do not make OpenCode, ChatGPT, a particular model, account, MCP server, or subscription mandatory.

## Context loading
Use progressive disclosure:
- Always: short root instructions and the active task.
- As needed: relevant project docs, code, tests, and one or more Skills from `.agents/skills/`.
- Rarely: historical decisions, broad research, archived material.

Never load every Skill or every document by default. See `.agents/skills/README.md` for the Skill catalog. Link to detailed references rather than copying them into multiple places.

## Complexity budget
Add a process, Skill, dependency, or document only when it solves a demonstrated recurring problem or materially reduces risk. Prefer deleting or simplifying unused process over expanding it. Measure the system by delivery speed, quality, rework, reliability, and resource use—not document or Skill count.
