---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/projects"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakebase Postgres

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/)

<!-- explainer:start -->
> **From Microsoft Learn** - Lakebase is a fully managed Postgres database integrated into the Databricks platform, with automatic scaling, instant branching, and native Unity Catalog integration.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lakebase is a fully managed Postgres database integrated into the Databricks platform. Build real-time transactional applications alongside your lakehouse data, with automatic scaling, instant branching, and native Unity Catalog integration.

- **Build low-latency apps:** Connect Databricks Apps or any application to Lakebase for transactional workloads.
- **Serve lakehouse data:** Sync Unity Catalog tables into Lakebase so applications can query them at low latency.
- **Store Postgres changes:** Store Postgres changes as Delta tables for downstream pipelines and audit.
- **AI and ML:** Use Lakebase as an online feature store for ML models, or as a state store for agents.

![Lakebase integration with Databricks services](<../_media/lakebase_full_functional_60c1a1_2a5e1f.png>)

## Get started

| Quickstart | Description |
| --- | --- |
| [Get a Postgres database](<get_started.md>) | Create a project, branch, and database. Connect with `psql` or any Postgres driver. |
| [Serve lakehouse data](<quickstart_synced_tables.md>) | Sync Unity Catalog tables into Postgres for low-latency app reads. |
| [Store Postgres changes in the lakehouse](<quickstart_lakebase_cdf.md>) | (Public Preview) Store Postgres changes as Delta with full change history. |
| [Build applications](<build_applications.md>) | Build apps backed by Lakebase using Databricks Apps, external integrations, or the Data API. |

## Key features

Explore features that optimize performance, reduce costs, and enable flexible development workflows.

| Feature | Description |
| --- | --- |
| [Autoscaling](<autoscaling.md>) | Automatically adjust compute resources based on workload demand. |
| [Scale to zero](<scale_to_zero.md>) | Automatically suspend inactive computes to minimize costs. |
| [Branches](<branches/_index.md>) | Create isolated branches for development and testing. |
| [Read replicas](<read_replicas.md>) | Create read-only replicas to scale read operations. |
| [Instant restore](<point_in_time_restore.md>) | Create a new branch from any point in time within your history window. |
| [High availability](<manage_high_availability/_index.md>) | Configure automatic failover to keep your database available during compute failures. |

## Connect and query

Use various tools and interfaces to connect to and query your database.

| Task | Description |
| --- | --- |
| [Connect to your database](<connect.md>) | Learn different ways to connect to your Lakebase database. |
| [Query with SQL Editor](<sql_editor.md>) | Use the built-in SQL Editor to query and manage your database. |
| [Tables editor](<table_editor.md>) | Use the visual interface to view, edit, and manage data and schemas. |
| [Postgres clients](<postgres_clients.md>) | Connect using standard Postgres clients and tools. |
| [Querying data at a point in time](<point_in_time_branching.md>) | Query data using point-in-time branches. |

## Databricks integrations

Connect Lakebase with your existing Databricks data and workflows.

| Integration | Description |
| --- | --- |
| [Register in Unity Catalog](<register_uc/_index.md>) | Register your Lakebase database in Unity Catalog for unified governance. |
| [Serve data with synced tables](<sync_tables/_index.md>) | Serve lakehouse data through your Lakebase database for low-latency applications. |
| [Lakebase Change Data Feed](<lakebase_cdf/_index.md>) | Store row-level changes from Lakebase Postgres tables as Unity Catalog Delta tables for downstream pipelines, audit, and external consumers. (Public Preview) |
| [Databricks Apps](<databricks_apps.md>) | Build and deploy interactive applications with Lakebase as the managed Postgres backend. |
| [Agent state and memory](<state_management.md>) | Store durable short-term and long-term agent memory in Lakebase for agents built with LangGraph or the OpenAI Agents SDK. |
| [Feature Store and Model Serving](<feature_store.md>) | Use Lakebase as a low-latency online feature store backend for ML models served with Model Serving. |

## Additional resources

| Resource | Description |
| --- | --- |
| [Use cases](<use_cases.md>) | Lakebase patterns: serve lakehouse data, replicate to the lakehouse, application backend, agents and ML. |
| [Region availability](<manage_projects.md#availability>) | Supported regions for Lakebase Postgres. |

Note

Lakebase Postgres is also available on the Neon.com platform. For documentation on using Lakebase Postgres through Neon.com, see the [Neon documentation](https://neon.com/docs/introduction).
