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
