---
name: ai-asset-pipeline
description: Use when a game task needs generated visual assets and an explicitly configured image-generation service such as local ComfyUI is available
---

# AI Asset Pipeline

## Purpose
Help the agent use approved image-generation tools for game assets without making any provider, model, or local service mandatory.

## Availability check
1. Inspect project instructions and documented tool configuration for an approved image-generation route.
2. If ComfyUI is configured, check whether its configured endpoint is reachable using the available integration. The common local default is `http://127.0.0.1:8188`, but never assume that address or probe arbitrary hosts.
3. Confirm which workflow, checkpoint/model, custom nodes, output directory, and generation limits are configured. Use an existing approved workflow where possible.
4. If the service or integration is unavailable, say so and continue with placeholders, user-provided assets, or another explicitly approved path. Do not pretend an image was generated.

## Tool selection policy

Choose the tool by asset complexity, importance, quality needs, and generation time—not by habit.

- **Prefer GPT image generation** for visually important or composition-heavy work: key art, large illustrations, environment backdrops, character concepts, complex scenes, and establishing or refining the game's visual direction. Use it only when an approved agent-accessible GPT image-generation integration is actually configured.
- **Prefer local ComfyUI** for small, bounded assets when the installed workflow is suitable: simple icons, buttons, badges, small decorative elements, compact props, and straightforward variations of an approved style. Keep requests modest because local generation may be slow on the workstation.
- **Prefer code or engine-native tools** for UI layout and behavior, text, simple geometric shapes, basic effects, and assets that are clearer or more reliable when built procedurally.
- **Combine tools when useful:** create or approve a strong visual reference with GPT, then use ComfyUI for a limited set of small matching assets. Do not force this pipeline when it adds delay without improving consistency.
- If ComfyUI is slow, repeatedly misses the target, or produces unsuitable results, stop speculative retries and choose another available route. Do not send large or complex generations to ComfyUI merely because it is local.
- Respect an explicit project or user choice of tool when it does not conflict with safety or technical constraints.

A ChatGPT subscription does not automatically make GPT image generation available to OpenCode or another agent. Verify an approved integration and its limits; never assume subscription access, API access, or unlimited generations.

## Generation workflow
1. Identify the exact asset need, target dimensions/aspect ratio, style reference, transparency needs, intended in-game use, and file format.
2. Prefer generating a small approved visual direction/sample before producing a batch. Do not invent a new art direction when the project has an approved one.
3. Reuse project-approved ComfyUI API-format workflows. Change only documented inputs (prompt, negative prompt, seed, dimensions, and other known parameters). Do not guess node IDs or input names; inspect the workflow and, when available, ComfyUI `/object_info`.
4. Submit jobs only through the configured integration. Track completion and retrieve outputs using the supported API/tool path.
5. Inspect generated assets for visual defects, consistency, readability, transparency, dimensions, and suitability at actual game scale.
6. Save accepted outputs into the project's agreed asset directory with descriptive filenames. Keep source workflow/configuration and generation metadata when useful for reproducibility; do not commit huge model weights or private machine configuration.
7. Update the asset list or relevant project documentation only when it materially helps future work.

## Approval and resource boundaries
- Ask before installing models, custom nodes, extensions, packages, or changing ComfyUI settings.
- Ask before downloading large model files, starting expensive/batch generation, overwriting existing assets, or using paid/cloud services.
- Respect configured limits for image count, resolution, steps, and retries. Avoid repeated speculative generations.
- Never expose local service endpoints, credentials, private paths, or machine details in public project files.
- Do not expose ComfyUI to the public internet as a convenience. Use only the already approved local/network configuration.
- Generated assets must follow the project's content, licensing, and platform requirements.

## Completion report
Report the asset paths, workflow/model identifiers when safe and useful, number of generations, checks performed, and any known limitations. Distinguish generated, selected, and merely proposed assets.
