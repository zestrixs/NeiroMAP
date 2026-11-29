# AI Asset Pipeline

## Goal

AI agents working on game projects should know that visual assets may be generated through an approved local image-generation setup, especially **ComfyUI running local image models**. This is an optional capability, not a Framework dependency.

The Framework does not bundle ComfyUI, install models, provide model weights, or guarantee that a machine has a working generation service. Each workstation/project must document its actual setup.

## How the pieces fit together

- **Agent / OpenCode:** decides when an asset is needed, prepares prompts, submits jobs through an available integration, inspects results, and places accepted files in the game project.
- **ComfyUI:** orchestrates image-generation workflows and the locally configured models, nodes, and processing steps.
- **Local model:** performs the actual image generation inside the configured workflow. Model choice and hardware requirements belong to the workstation setup.
- **Game repository:** stores accepted game-ready outputs and, when useful, the workflow or metadata needed to reproduce them.

ComfyUI exposes HTTP and WebSocket interfaces. Its documented server routes include workflow submission, queue/history inspection, image upload and output retrieval. See the [ComfyUI server API documentation](https://docs.comfy.org/development/comfyui-server/comms_routes) and [official WebSocket API example](https://github.com/Comfy-Org/ComfyUI/blob/master/script_examples/websockets_api_example.py).

## Optional workstation configuration

Record the following in a local, non-secret setup note or approved project configuration:

- Whether ComfyUI is installed and running.
- The reachable base URL (the common local default is `http://127.0.0.1:8188`; do not assume it).
- Which integration the agent can use: direct HTTP client, approved MCP bridge, or another tool.
- Approved API-format workflow files and their locations.
- Available model/checkpoint names, custom nodes, and output directory.
- Resource limits: maximum image dimensions, batch size, retry count, and any time budget.

Do not commit private machine paths, credentials, tokens, or sensitive host details. Do not expose a local ComfyUI server publicly. The agent must use only a configured and authorized endpoint; it must not scan the network or guess other hosts.

## Reuse a validated workflow

- Discover the environment when ComfyUI is first connected, or when a model, workflow, node package, or ComfyUI version changes.
- Once a workflow has successfully generated an accepted test asset, save its API-format JSON in an agreed project/workstation location and record its model and relevant dependency versions.
- On later tasks, check that this known workflow is present and compatible. Do not rebuild it or enumerate all installed models and nodes on every session.
- Revalidate only when submission fails, required nodes are missing, versions changed, or output quality indicates a real compatibility issue.
- Keep machine-specific paths and private configuration local. Commit a workflow only when it is portable and contains no private values.

## Recommended tool split

Use the following as a default, not a rigid restriction:

| Asset or task | Preferred route | Reason |
|---|---|---|
| Key art, large illustrations, detailed scenes, environment backdrops, character concepts | GPT image generation, when agent-accessible | Better suited to complex composition and deliberate visual direction |
| Simple icons, buttons, badges, small props, compact decorative assets | Local ComfyUI, when its workflow fits | Suitable for small, bounded generations without spending GPT image-generation capacity |
| Variations of an already approved style | ComfyUI for a small batch; GPT when the variation needs substantial redesign | Reuse a known visual direction where practical |
| UI layout, text, interactive controls, simple geometry and basic effects | Game code / engine-native tools | These are usually more reliable and editable as implementation than as flat images |

For a mixed task, GPT may establish or refine the visual reference, while ComfyUI produces a limited number of small assets that follow it. This is optional: do not add a second generation stage unless it improves the result.

The local machine may generate more slowly than a hosted image service. Therefore, do not assume ComfyUI is the cheapest option in total time, do not send complex or large jobs there by default, and stop repeated low-value retries. Choose the route that gives an acceptable result with the least wasted time and resources.

GPT image generation must be available through an integration the agent can actually use. A ChatGPT subscription does not automatically grant OpenCode access to ChatGPT's image tools or unlimited generations; verify the configured route and its limits. If no approved GPT integration is available, report that constraint and use the best available alternative.

## Agent behavior

When a task requires visual assets:

1. Check for an approved image-generation integration and documented configuration.
2. If available, load the `ai-asset-pipeline` Skill and inspect the approved workflow before submitting anything.
3. Confirm the intended visual direction and produce a small sample first when art direction is not yet approved.
4. Generate only the assets needed for the current milestone.
5. Inspect outputs in context and keep only accepted results.
6. If ComfyUI is unavailable, continue with placeholders or another user-approved approach and report the limitation honestly.

The agent must not install ComfyUI, download model weights, add custom nodes, alter settings, or start large batches without approval.

## Important distinction

Knowing that ComfyUI is a supported option does not mean the agent can access it. Actual generation requires all of the following:

- ComfyUI is installed and running.
- A suitable local model and required workflow dependencies are present.
- The agent has an approved way to reach the ComfyUI API (direct HTTP or an explicitly configured bridge/tool).
- The workflow is valid for the installed node/model versions.

ComfyUI's native server API is HTTP/WebSocket; an MCP connection is an optional bridge, not a built-in requirement. Verify the integration available in the actual OpenCode environment rather than assuming it exists.

## Scope

This document defines the optional asset-generation capability. It does not prescribe one image model, checkpoint, workflow, MCP server, or hardware configuration. Keep the core Framework portable; make workstation-specific adapters replaceable.
