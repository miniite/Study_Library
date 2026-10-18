---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/memory_pipelines/04_Run_a_pipeline_on_a_schedule"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/memory-pipelines"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent memory pipelines - Run a pipeline on a schedule

[← Steer distillation with instructions](<03_Steer_distillation_with_instructio.md>) · [Manage pipelines →](<05_Manage_pipelines.md>) · section 4/5 of [Agent memory pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Distill durable facts from agent session history into agent memory with memory pipelines that run on demand or about every 24 hours.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/memory-pipelines](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/memory-pipelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A scheduled pipeline runs automatically about every 24 hours. You can set the trigger when you create a pipeline, or change it later. The scheduler chooses when the first scheduled run starts. To distill existing conversations right away, start a run manually.

### Agent Bricks

To create a scheduled pipeline, pass `--trigger scheduled`. The default is `--trigger manual`:

```bash
agentbricks memory pipeline create \
  --session-store support-agent-sessions \
  --memory-store support-agent-memory \
  --trigger scheduled
```

To change the trigger of an existing pipeline, run the following:

```bash
agentbricks memory pipeline update <pipeline-id> --trigger scheduled
```

### REST API

To create a scheduled pipeline, set `dreamer_policy.trigger` to `SCHEDULED`:

```bash
curl -X POST "https://${DATABRICKS_HOST}/api/2.0/agents/memory-pipelines" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" -H "Content-Type: application/json" \
  -d '{"session_store": "support-agent-sessions", "memory_store": "support-agent-memory", "dreamer_policy": {"trigger": "SCHEDULED"}}'
```

To change the trigger of an existing pipeline, update `dreamer_policy.trigger` to `SCHEDULED` or `MANUAL_ONLY`:

```bash
curl -X PATCH "https://${DATABRICKS_HOST}/api/2.0/agents/memory-pipelines/<pipeline-id>?update_mask=dreamer_policy.trigger" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" -H "Content-Type: application/json" \
  -d '{"dreamer_policy": {"trigger": "SCHEDULED"}}'
```

You can also start a run of a scheduled pipeline manually, as long as no other run is in progress.
