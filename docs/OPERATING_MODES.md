# Operating Modes: Experimental and Production

NeiroMAP has two deliberately separate operating modes. They serve different goals and must not silently contaminate one another.

## 1. Experimental Mode — without NeiroMAP

**Purpose:** test raw model capability, compare models, and produce reproducible demonstrations of what a model can do without the framework.

### Allowed inputs

- The exact task prompt being tested.
- The same task-specific files, assets, and factual context for every compared run, when the task cannot be completed without them.
- The same explicitly documented tool access and execution environment for every compared run.

### Excluded

- NeiroMAP `AGENTS.md` or any other NeiroMAP instructions.
- NeiroMAP Skills or third-party Skills added through the framework.
- NeiroMAP templates, workflows, checklists, or ready-made methodologies.
- Game GDDs, internal technical docs, prior decisions, and project memory unless they are explicitly part of the identical test input.
- Previous model outputs or hidden assistance from a Production session.

### Isolation requirements

A clean prompt is not enough if the agent silently inherits instructions from its environment.

- Run from a clean, separate test directory or repository, not from inside the NeiroMAP or game-project repository.
- Ensure no parent directory contributes an `AGENTS.md` or other agent instruction file.
- Use a clean agent profile/session. Disable user-level custom instructions, global Skills, memory, and connected knowledge sources that could influence the result.
- Do not expose Production files, Notion project pages, previous outputs, or shared working directories to the test agent.
- Keep the same model settings, tool permissions, files, network access, time/token budget, and number of attempts across compared runs. Record unavoidable differences.
- Preserve the original prompt verbatim. Do not quietly improve it for one model.

If the host or agent cannot guarantee a clean context, label the run **"Experimental — isolation not verified"** rather than presenting it as a clean baseline.

## 2. Production Mode — with NeiroMAP

**Purpose:** build and maintain actual games with a repeatable, quality-controlled workflow.

Production may use:

- Shared NeiroMAP `AGENTS.md` instructions.
- Relevant Skills loaded on demand.
- The game's GDD, technical documentation, assets, and accepted decisions.
- Planning and implementation workflows appropriate to task complexity.
- Code, integration, functional, visual, and performance checks as relevant.
- Git checkpoints, review, rollback, and concise handoffs.
- Optional image generation through a configured local service such as ComfyUI, using the `ai-asset-pipeline` Skill when relevant. This is not required for Production Mode and must not be assumed available.

Production is not constrained to the minimal inputs of an isolated model experiment. Its goal is a reliable game-development result, not a raw capability measurement.

## 3. Fair comparison protocol

There are two different questions. Do not mix them into one result.

### A. Does the Framework help?

Compare the **same model** in controlled conditions. For more diagnostic detail, use three runs:

| Condition | Setup | What it isolates |
|---|---|---|
| Baseline | Experimental Mode, clean environment, no NeiroMAP | Model performance without the Framework |
| Rules only | Same task with the compact root `AGENTS.md`; no optional Skills or unrelated Framework docs | Overhead and effect of baseline instructions |
| Full relevant Framework | Same task with `AGENTS.md` and only Skills/references triggered by that task | Added value and cost of task-relevant guidance |

Keep the task scope, source materials, model version, reasoning settings, available tools, permissions, and resource budget as close as possible. The Framework's instructions and relevant Skills are the intentional differences. Do not give one run extra work such as first-time tool setup, repository exploration, asset redesign, or documentation unless the same work is required in every condition.

Separate one-time setup from routine task cost. If a validated ComfyUI workflow or other tool configuration is already available in normal production, either provide the same prepared setup to every condition or report setup cost separately. Do not charge workflow creation to only one side of an A/B test.

### B. Which model performs better?

Compare models within the same mode. Give each model the same prompt, context package, tools, permissions, settings where comparable, and budget. Record model/version and any settings that cannot be matched.

Do not compare one model in Experimental Mode against another model in Production Mode and call it a model comparison: that changes two variables at once.

## 4. What to record

For each run, record a compact experiment card:

- Experiment ID and date.
- Question being tested: Framework impact or model comparison.
- Mode/condition: Baseline, Rules only, or Full relevant Framework.
- Exact prompt and hash/version of supplied files.
- Model name/version and relevant settings.
- Tool access, permissions, network access, and environment.
- Time, token/usage budget, and number of attempts, if available.
- Input, output, cache-read, and tool-call counters separately when available; retain the UI's displayed usage as a separate metric if its definition differs.
- Output artifact and the checks actually performed.
- Evaluation rubric and score, preferably assessed without knowing which condition produced the output.
- Isolation status and any deviations from the protocol.

Do not add cache-read counters to fresh input/output totals unless the provider's documented accounting says to do so. Different interfaces may display different usage definitions; report the source and definition rather than silently reconciling them.

For stochastic tasks, repeat runs where practical. One successful or failed attempt is an anecdote, not strong evidence. Use the same scoring rubric for every condition and distinguish objective checks from subjective ratings.

## 5. Reporting results publicly

When publishing a comparison or video:

- State the mode and exact conditions.
- Show the original prompt or provide it with the result.
- Disclose model versions, relevant settings, tools, and material differences.
- Do not imply that Experimental Mode was used if hidden instructions, memory, Skills, or project context were present.
- Do not describe a single run as proof that a model or Framework is universally better.
- Keep raw outputs and experiment notes so the comparison can be checked later.

## 6. Separation rule

Experimental and Production work must use separate directories, repositories, or otherwise demonstrably isolated workspaces. Experimental outputs may be archived as experiment artifacts, but they must not be fed back into a live comparison or Production context unless intentionally added as an explicit, documented input.

There is no magic toggle that can make a contaminated session clean. When in doubt, start a new isolated workspace.

## 7. Current implementation status

These modes are currently an operating standard, not an automated switch or installer. The operator must create and verify the clean Experimental environment. Production uses the framework files present in the active game workspace.

Future automation may add separate launch profiles or experiment logging, but it must preserve the isolation rules above.
