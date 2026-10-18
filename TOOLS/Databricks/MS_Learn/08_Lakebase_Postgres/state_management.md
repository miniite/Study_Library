---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/state_management"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/state-management"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent state and memory

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/state-management)

<!-- explainer:start -->
> **From Microsoft Learn** - Use Lakebase Postgres for durable agent state and memory in agents built with LangGraph or the OpenAI Agents SDK.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/state-management](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/state-management); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Agents need persistent storage to maintain context across turns and sessions. Lakebase provides a fully managed Postgres backend for storing agent state and memory, integrating natively with Databricks authentication and scaling automatically with your workload.

## Short-term vs. long-term memory

| Short-term memory | Long-term memory |
| --- | --- |
| Captures context within a single conversation session using thread IDs and checkpointing. Lets agents answer follow-up questions with awareness of earlier turns. | Extracts and stores key insights across multiple conversations. Enables personalized responses based on past interactions. Builds a user knowledge base that improves over time. |

You can implement either or both memory types in the same agent.

## Deployment options

Lakebase-backed agent memory is supported on two Databricks deployment targets:

**Databricks Apps**: Deploy agents as interactive applications with short-term or long-term memory, using LangGraph checkpointers or the OpenAI Agents SDK. Databricks handles authentication between the app and Lakebase automatically.

See [Agent memory](<../13_Develop_agents/managed_memory/_index.md>).

**Model Serving**: Deploy agents to Model Serving endpoints with Lakebase-backed checkpoints. Supports LangGraph time travel to resume or fork conversations from any checkpoint. See [Agent memory (Model Serving)](<../13_Develop_agents/stateful_agents_model_serving/_index.md>).

## Implementation

For agent memory and session options built on Lakebase, see:

- [Agent memory](<../13_Develop_agents/managed_memory/_index.md>)
- [Agent memory (Model Serving)](<../13_Develop_agents/stateful_agents_model_serving/_index.md>)

## Additional resources

- [Using Lakebase with Databricks Apps](<databricks_apps.md>)
- [Autoscaling](<autoscaling.md>)
- [Run agents on Databricks Apps using the legacy agent server](<../13_Develop_agents/author_agent/_index.md>)
