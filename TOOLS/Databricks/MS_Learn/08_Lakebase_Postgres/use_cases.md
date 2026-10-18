---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/use_cases"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/use-cases"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use cases

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/use-cases)

<!-- explainer:start -->
> **From Microsoft Learn** - Lakebase use cases: serve lakehouse data, replicate to the lakehouse, application backend, and agents and ML.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/use-cases](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/use-cases); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lakebase supports three primary patterns: [serve lakehouse data](#serve-data) in Postgres, run an [application backend](#app-backend), and power [agents and ML](#ai-agents). Each pattern uses Postgres alongside Unity Catalog to give your application a low-latency database that stays in sync with the lakehouse.

To migrate an existing Postgres database into Lakebase or replicate between Postgres databases, use [logical replication](<logical_replication.md>). For a comparison of all the ways to move data in and out of Lakebase, see [Move data in and out of Lakebase](<move_data_in_and_out.md>).

## Serve lakehouse data

![Lakehouse rows synced into Lakebase Postgres for low-latency app reads](<../_media/hero_serve_data_f2fda5_e53d53.png>)

Synced tables bring Unity Catalog data into your Lakebase database for low-latency transactional reads. Pick a source table, choose a sync mode, and the pipeline is fully managed. No sync scripts, no external orchestration, no jobs to monitor. Continuous mode keeps data within seconds of the source. Triggered mode balances freshness and cost with scheduled incremental updates. Your application always serves the latest analytics alongside its own operational data.

| First steps | Learning path |
| --- | --- |
| - [Create a synced table](<quickstart_synced_tables.md>) - [Schedule ongoing syncs](<sync_tables/_index.md>) | - [Sync modes](<sync_tables/_index.md>) — Snapshot, Triggered, or Continuous - [Data type mapping](<sync_tables/_index.md>) — UC to Postgres type compatibility - [Capacity planning](<sync_tables/_index.md>) — connection limits, throughput rates - [Register in Unity Catalog](<register_uc/_index.md>) — cross-source queries across operational and analytical data |

## Application backend

![Standard Postgres clients connect to Lakebase Postgres](<../_media/hero_build_apps_ff8d03_567cc3.png>)

Your application connects to Lakebase the same way it connects to any Postgres database. Use the drivers and frameworks you already know. When your app gets a traffic spike, autoscaling adds compute without dropping connections. When traffic stops, scale-to-zero suspends the database and reactivates in hundreds of milliseconds on the next query. You don't provision for peak and you don't pay for idle. For development, branching gives every developer an isolated copy of the production database with no data seeding, no storage duplication, and no waiting.

| First steps | Learning path |
| --- | --- |
| - [Build a Databricks App](<databricks_apps.md>) — deploy a template with managed credentials - [Connect your own application](<build_applications.md>) — custom Databricks App, SDK, or API | - [How autoscaling works](<autoscaling.md#how-autoscaling-works>) — compute behavior under load - [Scale to zero](<scale_to_zero.md#how-scale-to-zero-works>) — suspension, reactivation, idle timeout - [How branches work](<branches/01_How_branches_work.md#how-branches-work>) — copy-on-write isolation for dev/test - [Authentication](<authentication/_index.md>) — token rotation for production apps |

## Agents and ML

![Agents store memory and models read features through Lakebase Postgres, synced with the lakehouse](<../_media/hero_ai_agents_2b2087_399905.png>)

Lakebase serves as the backend for agent memory and real-time feature serving. Agents built with LangGraph or the OpenAI Agents SDK store conversation state and long-term memory in Postgres. Models served with Model Serving access feature data through Online Feature Stores that are powered by Lakebase. Both benefit from automatic scaling, scale-to-zero, and Unity Catalog governance.

| First steps | Learning path |
| --- | --- |
| - [Deploy an agent on Databricks Apps](<../13_Develop_agents/author_agent/_index.md>) — clone a template and deploy - [Agent state and memory](<state_management.md>) — add short-term and long-term memory with Lakebase | - [Agent memory](<../13_Develop_agents/managed_memory/_index.md>): long-term memory and conversation history for agents - [Stateful agents on Model Serving](<../13_Develop_agents/stateful_agents_model_serving/_index.md>) — time travel, checkpoint management - [Feature Store and Model Serving](<feature_store.md>) — low-latency feature data powered by Lakebase - [Online Feature Stores](<../15_Machine_learning/online_feature_store/_index.md>) — create, publish, and manage feature stores - [Hybrid vector and keyword search](<lakebase_search/_index.md>) — semantic and full-text search with `lakebase_vector` and `lakebase_text` extensions |
