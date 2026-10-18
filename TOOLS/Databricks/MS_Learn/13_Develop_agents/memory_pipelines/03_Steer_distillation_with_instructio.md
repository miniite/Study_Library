---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/memory_pipelines/03_Steer_distillation_with_instructio"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/memory-pipelines"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent memory pipelines - Steer distillation with instructions

[← Get started](<02_Get_started.md>) · [Run a pipeline on a schedule →](<04_Run_a_pipeline_on_a_schedule.md>) · section 3/5 of [Agent memory pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Distill durable facts from agent session history into agent memory with memory pipelines that run on demand or about every 24 hours.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/memory-pipelines](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/memory-pipelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Instructions tell the pipeline what to keep and how to organize it. The pipeline applies them at every stage. Use them for high-level guidance, such as:

- The topics to focus on, such as customer preferences and account details.
- The content to skip, such as one-off troubleshooting steps.
- The paths to organize entries under.

Without layout instructions, the pipeline follows the layout of the store's existing entries, or derives a topic-based layout when the store is empty. It doesn't rename existing entries to match a new layout. To change a specific entry, edit it with the memory store's update operation instead of with instructions.

You can set instructions when you create a pipeline and change them later. The next run uses the new instructions.

### Agent Bricks

To set instructions when you create a pipeline, pass `--instructions`:

```bash
agentbricks memory pipeline create \
  --session-store support-agent-sessions \
  --memory-store support-agent-memory \
  --instructions "Focus on durable customer preferences and account details. Ignore one-off troubleshooting steps. Organize entries under /preferences/ and /account/."
```

To load longer instructions from a UTF-8 file, pass `--instructions @<path-to-file>` instead.

To change the instructions of an existing pipeline, run the following:

```bash
agentbricks memory pipeline update <pipeline-id> \
  --instructions "Keep only durable customer preferences."
```

### REST API

In the REST API, a pipeline's `dreamer_policy` object holds its distillation settings: `instructions` and `trigger`. To set instructions when you create a pipeline, include them in `dreamer_policy.instructions`:

```bash
curl -X POST "https://${DATABRICKS_HOST}/api/2.0/agents/memory-pipelines" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" -H "Content-Type: application/json" \
  -d '{"session_store": "support-agent-sessions", "memory_store": "support-agent-memory", "dreamer_policy": {"instructions": "Focus on durable customer preferences and account details. Ignore one-off troubleshooting steps. Organize entries under /preferences/ and /account/."}}'
```

To change the instructions of an existing pipeline, update `dreamer_policy.instructions`:

```bash
curl -X PATCH "https://${DATABRICKS_HOST}/api/2.0/agents/memory-pipelines/<pipeline-id>?update_mask=dreamer_policy.instructions" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" -H "Content-Type: application/json" \
  -d '{"dreamer_policy": {"instructions": "Keep only durable customer preferences."}}'
```
