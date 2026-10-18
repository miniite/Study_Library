---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/memory_pipelines/01_Requirements_How_memory_pipelines"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/memory-pipelines"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent memory pipelines - Requirements + How memory pipelines work

[← overview](<_index.md>) · [Get started →](<02_Get_started.md>) · section 1/5 of [Agent memory pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Distill durable facts from agent session history into agent memory with memory pipelines that run on demand or about every 24 hours.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/memory-pipelines](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/memory-pipelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

- A [session store](<../managed_sessions/_index.md>) that holds your agent's conversations, and a [memory store](<../managed_memory/_index.md>) to write memories to.
- Access to both stores for the identity that creates the pipeline, including permission to create tables in the memory store's database. Pipeline runs use that identity.
- Permission to query the model that the pipeline uses for distillation.
- To use the CLI, install `databricks-agentbricks` 0.5.0 and above. You can also call the [REST API](#get-started) directly from any language.

A memory pipeline is an agent memory resource that connects one session store to one memory store. It isn't related to Lakeflow pipelines. A session store can feed more than one memory store, but each pair of session store and memory store can have only one pipeline.

- **Model calls through Unity Gateway:** The pipeline calls its distillation model through [Unity Gateway](<../../27_Unity_Catalog/ai_governance.md>).
- **Your choice of model:** You choose the model when you create a pipeline and can change it later. If you don't choose one, the pipeline uses a default model.
- **Manual or scheduled runs on serverless compute:** You start runs yourself, or configure the pipeline to run on a schedule about every 24 hours. Either way, each run executes as a job on serverless compute, using the identity that created the pipeline.

Each run of the pipeline processes every actor in the session store separately:

1. **Distill:** The pipeline reads the actor's new conversations and uses an LLM to extract durable facts from them.
2. **Merge:** The pipeline deduplicates the new facts and merges them into topic-based memory entries under the same `actor_id` in the memory store.
3. **Maintain:** The pipeline reorganizes the actor's memory. It merges entries that overlap and splits entries that grow too large.

Memory pipeline runs keep a checkpoint for each actor ID. A run processes all of an actor's sessions since that actor's last successful run, so the first run processes the actor's full history. If a run fails for one actor, it continues with the other actors, and the next run retries the failed actor from its checkpoint.

The `actor_id` links the two stores. A pipeline processes only actors that have sessions in the session store, and it writes each actor's memories under the same `actor_id` that the actor's sessions use. By default, a pipeline runs only when you start a run. You can also [run it on a schedule](#run-a-pipeline-on-a-schedule).

Note

Maintenance applies to all of an actor's memory entries, including entries your agent saved directly. A pipeline can rewrite, merge, split, or delete any entry under an `actor_id` it processes.

### What a pipeline keeps

A pipeline extracts individual, durable facts from conversations. It's designed to keep:

- Facts that the user states explicitly and preferences that they express, without inferring beyond what the conversation says.
- Corrections and explicit feedback, such as which source to use for revenue figures.
- Durable domain knowledge, such as authoritative sources, metric definitions, terminology, and team conventions, as well as workflows and ongoing projects.

It's designed to skip:

- Values from live sources that change over time, such as a table's current row count. It records how to find or compute the value instead.
- Details that the agent can look up with its tools, such as a table's schema.
- Secrets, such as passwords, API keys, and tokens.
