---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/memory_pipelines/02_Get_started"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/memory-pipelines"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent memory pipelines - Get started

[← Requirements + How memory pipelines work](<01_Requirements_How_memory_pipelines.md>) · [Steer distillation with instructions →](<03_Steer_distillation_with_instructio.md>) · section 2/5 of [Agent memory pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Distill durable facts from agent session history into agent memory with memory pipelines that run on demand or about every 24 hours.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/memory-pipelines](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/memory-pipelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These examples create a memory pipeline for a support agent's session and memory stores, start a run, and check its result. Identify each store by its ID, the identifier you chose when you created the store, or by its resource name, such as `memory-stores/support-agent-memory`. Choose the client that fits your project.

### Agent Bricks

The [Agent Bricks CLI](<../agent_bricks_cli/_index.md>) uses your saved Databricks CLI profile to authenticate.

1. Install the Agent Bricks CLI, or upgrade it to 0.5.0 and above:

   ```bash
   pip install --upgrade databricks-agentbricks
   ```
2. Create a pipeline that distills the `support-agent-sessions` session store into the `support-agent-memory` memory store. `--model` is optional. If you omit it, the pipeline uses a default model:

   ```bash
   agentbricks memory pipeline create \
     --session-store support-agent-sessions \
     --memory-store support-agent-memory \
     --model system.ai.claude-sonnet-5
   ```

   The command returns the pipeline's resource name, in the form `memory-pipelines/<pipeline-id>`.
3. Start a run of the pipeline:

   ```bash
   agentbricks memory pipeline run <pipeline-id>
   ```

   The command returns the run's resource name, in the form `memory-pipelines/<pipeline-id>/runs/<run-id>`, and its `RUNNING` state.
4. The CLI doesn't report a run's result. To check it, set `DATABRICKS_HOST` to your workspace hostname, generate an OAuth token, and call the REST API:

   ```bash
   export DATABRICKS_TOKEN=$(databricks auth token --profile <profile> | jq -r .access_token)
   curl "https://${DATABRICKS_HOST}/api/2.0/agents/memory-pipelines/<pipeline-id>/runs/<run-id>" \
     -H "Authorization: Bearer ${DATABRICKS_TOKEN}"
   ```

### REST API

The CLI calls the REST API under `/api/2.0/agents/memory-pipelines`. Call it directly from any language.

1. Generate an OAuth token with the Databricks CLI:

   ```bash
   databricks auth login --host ${DATABRICKS_HOST}
   export DATABRICKS_TOKEN=$(databricks auth token | jq -r .access_token)
   ```
2. Create a pipeline that distills memories from `support-agent-sessions` and saves them to `support-agent-memory`. `model` is optional. If you omit it, the pipeline uses a default model:

   ```bash
   curl -X POST "https://${DATABRICKS_HOST}/api/2.0/agents/memory-pipelines" \
     -H "Authorization: Bearer ${DATABRICKS_TOKEN}" -H "Content-Type: application/json" \
     -d '{"session_store": "support-agent-sessions", "memory_store": "support-agent-memory", "model": "system.ai.claude-sonnet-5"}'
   ```

   The response's `name` field holds the pipeline's resource name, in the form `memory-pipelines/<pipeline-id>`.
3. Start a run of the pipeline:

   ```bash
   curl -X POST "https://${DATABRICKS_HOST}/api/2.0/agents/memory-pipelines/<pipeline-id>/run" \
     -H "Authorization: Bearer ${DATABRICKS_TOKEN}" -H "Content-Type: application/json" \
     -d '{}'
   ```

   The response's `name` field holds the run's resource name, in the form `memory-pipelines/<pipeline-id>/runs/<run-id>`.
4. Check the run's result:

   ```bash
   curl "https://${DATABRICKS_HOST}/api/2.0/agents/memory-pipelines/<pipeline-id>/runs/<run-id>" \
     -H "Authorization: Bearer ${DATABRICKS_TOKEN}"
   ```

After a run succeeds, your agent can recall the new memories with the memory store's list and search operations. See [Agent memory](<../managed_memory/_index.md>).

## Monitor pipeline runs

A run's `state` is one of the following:

| State | Meaning |
| --- | --- |
| `RUNNING` | The run is pending or in progress. |
| `SUCCEEDED` | The run processed every actor successfully. |
| `FAILED` | The run finished with an error for one or more actors. The `error` field describes the failure. |
| `CANCELLED` | The run was cancelled before it completed. |
