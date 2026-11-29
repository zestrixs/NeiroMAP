---
name: roblox-dev-skill
description: Use for Roblox, Luau, or Roblox Studio work: scripting, architecture, networking, persistence, security, UI, performance, assets, migration, monetization, or Studio MCP. Read only the reference needed for the task.
---

# Roblox development

A focused, source-backed reference for Roblox and Luau development. It is not a tool or MCP server; it provides knowledge and workflow guidance.

## Core rules

- Prefer current official Roblox Creator Documentation and Luau documentation over memory. The upstream references were checked against Studio 0.748.0.7481526 / Luau 0.748 on 2026-11-23. Roblox updates frequently; verify version-sensitive APIs and rollout status before relying on them.
- Use `--!strict` for new Luau scripts where practical. Follow the existing project's architecture and naming conventions.
- Keep gameplay authority on the server. Treat all client input and remote arguments as untrusted; validate types, ranges, ownership, permissions, and rate limits server-side.
- Design persistence for retries, failures, duplicate requests, and player data isolation. Never assume a DataStore call always succeeds.
- Optimize based on likely bottlenecks and measurements, not guesses. Consider mobile devices and network latency.
- Inspect existing project structure and relevant scripts before changing an existing game.
- Test behavior in Studio when available. Do not claim code was run or verified unless it actually was.
- If Studio MCP tools are available, first identify the target Studio/place and current mode. Read `references/agent-safety.md` before the first mutation. Do not save, publish, upload assets, or make persistent account/place changes unless the user explicitly authorizes that action.
- If Studio MCP is unavailable, provide code and clear test steps; do not imply direct access to the user's local Studio.

## Progressive disclosure

Do not load all references. Select only the one or two relevant files from this routing table:

| Task | Read |
|---|---|
| Luau syntax, types, style | `references/luau-fundamentals.md` |
| Services, project layout, architecture, Rojo | `references/project-structure.md` |
| DataStores, ProfileStore, player persistence | `references/datastore-persistence.md` |
| RemoteEvents, replication, client/server communication | `references/networking.md` |
| Exploit resistance and server-side validation | `references/security-hardening.md` |
| Agent access to Studio and safe mutations | `references/agent-safety.md` |
| Profiling, memory, streaming, runtime performance | `references/performance-optimization.md` |
| GUI, HUD, menus, responsive UI | `references/ui-systems.md` |
| Deprecated APIs and incremental migration | `references/legacy-migration.md` |
| Game passes, developer products, monetization | `references/monetization.md` |
| Models, meshes, place files, asset import/export | `references/file-formats-and-assets.md` |
| Plugins, engine limits, HttpService | `references/studio-plugins-and-limits.md` |
| Studio MCP tools and built-in `rbx-*` skills | `references/mcp-integration.md` |
| End-to-end implementation and testing examples | `references/worked-examples.md` |

For a task spanning multiple domains, load only the smallest useful combination. Do not read the full library by default.

## Workflow

1. Understand the requested behavior and inspect relevant existing code.
2. Choose the smallest implementation that fits the current project.
3. Check security, persistence, and performance implications when relevant.
4. Implement a small, testable slice.
5. Run the most relevant available checks or Studio playtest.
6. Review the change and report evidence, limitations, and anything not tested.

Do not turn this into mandatory ceremony for simple questions or tiny changes.
