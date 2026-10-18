---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/existing_agent_tutorial/06_Step_6_Create_a_memory_pipeline"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/existing-agent-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Add sessions and memory to an existing agent - Step 6: Create a memory pipeline

[← Step 5: Give the agent memory](<05_Step_5_Give_the_agent_memory.md>) · [Step 7: Grant your deployed agent access →](<07_Step_7_Grant_your_deployed_agent_a.md>) · section 6/8 of [Tutorial: Add sessions and memory to an existing agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Add Azure Databricks agent sessions, memory, and memory pipelines to an existing OpenAI Agents SDK, LangGraph, or custom Python agent with the AgentKit SDK.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/existing-agent-tutorial](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/existing-agent-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A memory pipeline reads the conversations in your session store and distills durable facts, preferences, and decisions for each actor into the memory store. It also merges overlapping entries over time, so your agent's memory stays consolidated without extra agent code.

1. Create a pipeline that connects the two stores:

   ```bash
   agentbricks memory pipeline create \
     --session-store support-agent-sessions \
     --memory-store support-agent-memory \
     --trigger scheduled \
     --model system.ai.claude-sonnet-5 \
     --instructions "Focus on durable customer preferences and account details. Ignore one-off troubleshooting steps."
   ```

   - `--trigger scheduled` runs the pipeline automatically about every 24 hours. Without it, the pipeline uses the default trigger, `manual`, and runs only when you start a run. See [Run a pipeline on a schedule](<../memory_pipelines/04_Run_a_pipeline_on_a_schedule.md#run-a-pipeline-on-a-schedule>).
   - `--model` sets the model that distills memories. You can use any model that you have permission to query. If you omit `--model`, the pipeline uses a default model that Azure Databricks chooses.
   - `--instructions` is optional and steers what the pipeline keeps. See [Steer distillation with instructions](<../memory_pipelines/03_Steer_distillation_with_instructio.md#steer-distillation-with-instructions>).

   The command returns the pipeline's resource name, in the form `memory-pipelines/<pipeline-id>`. For every option, run `agentbricks memory pipeline create --help` or see the [Agent Bricks CLI command reference](https://github.com/databricks/databricks-ai-bridge/blob/main/integrations/agentbricks/cli.md).
2. The scheduler chooses when the first scheduled run starts. To distill the conversations already in the session store, start a run now:

   ```bash
   agentbricks memory pipeline run <pipeline-id>
   ```

   The command returns the run's resource name, in the form `memory-pipelines/<pipeline-id>/runs/<run-id>`.
3. Check the run's result with the REST API. Set `DATABRICKS_HOST` to your workspace hostname, then run the following:

   ```bash
   export DATABRICKS_TOKEN=$(databricks auth token --profile <profile> | jq -r .access_token)
   curl "https://${DATABRICKS_HOST}/api/2.0/agents/memory-pipelines/<pipeline-id>/runs/<run-id>" \
     -H "Authorization: Bearer ${DATABRICKS_TOKEN}"
   ```

   When the run's `state` is `SUCCEEDED`, the distilled memories are in the memory store.

Pipeline runs use the identity that created the pipeline, not your agent's identity. A pipeline can rewrite, merge, or delete any entry under an `actor_id` that it processes, including entries that your agent saved with memory tools. For the REST API, run states, and limitations, see [Agent memory pipelines](<../memory_pipelines/_index.md>).

### Record a transcript for LangGraph agents

A memory pipeline distills only user and assistant messages. The LangGraph checkpointer stores serialized checkpoints, so a pipeline that reads the checkpointer's session store finds no messages to distill. To use a pipeline with a LangGraph agent, also append each turn's messages to a separate session store, and create the pipeline on that store:

```python
transcripts = client.session_stores.create("support-agent-transcripts")  # Create once.

def start_conversation(user_id: str, conversation_id: str) -> None:
    transcripts.add(actor_id=user_id, session_id=conversation_id)

def record_turn(conversation_id: str, message: str, reply: str) -> None:
    transcripts.get(conversation_id).append_items(
        [
            {"type": "message", "role": "user", "content": message},
            {"type": "message", "role": "assistant", "content": reply},
        ]
    )
```

Call `start_conversation` when a conversation begins, before its first `ainvoke`, and call `record_turn` after each `ainvoke`. Pass `--session-store support-agent-transcripts` when you create the pipeline. Alternatively, skip the pipeline and let the agent save memory with memory tools.
