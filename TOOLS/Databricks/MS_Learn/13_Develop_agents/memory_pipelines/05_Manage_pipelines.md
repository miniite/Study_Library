---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/memory_pipelines/05_Manage_pipelines"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/memory-pipelines"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent memory pipelines - Manage pipelines

[← Run a pipeline on a schedule](<04_Run_a_pipeline_on_a_schedule.md>) · [overview ↑](<_index.md>) · section 5/5 of [Agent memory pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Distill durable facts from agent session history into agent memory with memory pipelines that run on demand or about every 24 hours.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/memory-pipelines](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/memory-pipelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following commands list, inspect, update, and delete pipelines. Each CLI command accepts either the pipeline ID or its full `memory-pipelines/<pipeline-id>` resource name.

| Task | Agent Bricks CLI | REST API |
| --- | --- | --- |
| List pipelines | `agentbricks memory pipeline list` | `GET /api/2.0/agents/memory-pipelines` |
| Get a pipeline | `agentbricks memory pipeline get <pipeline-id>` | `GET /api/2.0/agents/memory-pipelines/<pipeline-id>` |
| Update a pipeline | `agentbricks memory pipeline update <pipeline-id>` with `--display-name`, `--model`, `--trigger`, or `--instructions` | `PATCH /api/2.0/agents/memory-pipelines/<pipeline-id>` with an `update_mask` of `display_name`, `model`, `dreamer_policy.trigger`, or `dreamer_policy.instructions` |
| Delete a pipeline | `agentbricks memory pipeline delete <pipeline-id>` | `DELETE /api/2.0/agents/memory-pipelines/<pipeline-id>` |

If you don't set a display name, the pipeline gets one based on its session store and memory store names. To switch a pipeline back to the default model, update its model to an empty value, such as `--model ""`. Model and instruction changes apply to the next run.

Deleting a pipeline deletes its backing job and stops future runs. A run that is already in progress continues to completion. Memory entries that the pipeline already wrote stay in the memory store.

## Limitations

- The session store and memory store are fixed when you create a pipeline. To change either one, delete the pipeline and create a new one.
- If a pipeline already connects the same session store and memory store, creating another one fails with `ALREADY_EXISTS`.
- A pipeline has one run in progress at a time. Starting a run while another is in progress fails with an `ABORTED` error.
- Scheduled pipelines run about every 24 hours. You can't set a different interval or a cron schedule.
- A pipeline processes only actors that have sessions in the session store. Memory entries for actors without sessions are left unchanged.
- If the session store has more than about 1,200 actors with UUID actor IDs, the run fails. The limit is 48 KiB of serialized actor IDs, so shorter IDs allow more actors.

## Additional resources

- [Agent memory](<../managed_memory/_index.md>)
- [Agent sessions](<../managed_sessions/_index.md>)
- [Agent memory and sessions](<../stateful_agents.md>)
- [Agent API reference](https://docs.databricks.com/api/workspace/)
