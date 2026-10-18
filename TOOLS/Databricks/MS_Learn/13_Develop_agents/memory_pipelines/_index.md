---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/memory_pipelines"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/memory-pipelines"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent memory pipelines

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/memory-pipelines)

<!-- explainer:start -->
> **From Microsoft Learn** - Distill durable facts from agent session history into agent memory with memory pipelines that run on demand or about every 24 hours.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/memory-pipelines](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/memory-pipelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

A memory pipeline builds long-term memory from your agent's past conversations. It reads conversation history from a [session store](<../managed_sessions/_index.md>), and distills long-term memories, such as facts, preferences, and procedures, into a [memory store](<../managed_memory/_index.md>). Your agent then recalls those memories in later conversations the same way it recalls memories it saved itself.

An agent that saves memories during a conversation writes them one conversation at a time, with only that conversation's context. Over many conversations, its memory collects overlapping and conflicting entries, and facts that the agent didn't think to save don't reach memory. A memory pipeline works after the fact, with all of an actor's conversations and existing memory in view, so it can capture what the agent missed and keep memory consolidated.

Use a memory pipeline when you want to:

- Build long-term memory from conversations without adding memory-writing tools to your agent.
- Backfill memory from conversation history that a session store already holds.
- Keep memory organized over time by merging overlapping entries and splitting oversized ones.

You can use a memory pipeline alone or alongside [memory tools](<../managed_memory/02_Get_started.md#give-your-agent-memory-tools>) that your agent calls during a conversation.

Note

Memory pipeline runs use [serverless general compute pricing](https://www.databricks.com/product/pricing/datascience-ml) for the job and [Foundation Model Serving pricing](https://www.databricks.com/product/pricing/foundation-model-serving) for model calls.

## Sections (read in order)

1. [Requirements + How memory pipelines work](<01_Requirements_How_memory_pipelines.md>)
2. [Get started](<02_Get_started.md>)
3. [Steer distillation with instructions](<03_Steer_distillation_with_instructio.md>)
4. [Run a pipeline on a schedule](<04_Run_a_pipeline_on_a_schedule.md>)
5. [Manage pipelines](<05_Manage_pipelines.md>)
