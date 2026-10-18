---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/stateful_agents_model_serving/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/stateful-agents-model-serving"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent memory (Model Serving) - Requirements

[← overview](<_index.md>) · [Query your deployed agent →](<02_Query_your_deployed_agent.md>) · section 1/3 of [Agent memory (Model Serving)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how to build agents with memory capabilities using Custom Agents with Lakebase as the durable memory store for both short-term and long-term memory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/stateful-agents-model-serving](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/stateful-agents-model-serving); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- A Lakebase instance, see [Lakebase Postgres](<../../08_Lakebase_Postgres/projects.md>).

## Short-term vs. long-term memory

Short-term memory captures context in a single conversation session while long-term memory extracts and stores key information across multiple conversations. You can build your agent with either or both types of memory.

![Agents with short-term and long-term memory](<../../_media/agent_memory_16e3e5_854ca6.png>)

| Short-term memory | Long-term memory |
| --- | --- |
| Capture context in a single conversation session using thread IDs and checkpointing Maintain context for follow-up questions within a session Debug and test conversation flows using [time travel](#time-travel) | Automatically extract and store key insights across multiple sessions Personalize interactions based on past preferences Build a knowledge base about users that improves responses over time |

## Notebook examples

#### Agent with short-term memory

[Get notebook](https://docs.databricks.com/notebooks/source/generative-ai/short-term-memory-agent-lakebase.html)

#### Agent with long-term memory

[Get notebook](https://docs.databricks.com/notebooks/source/generative-ai/long-term-memory-agent-lakebase.html)
