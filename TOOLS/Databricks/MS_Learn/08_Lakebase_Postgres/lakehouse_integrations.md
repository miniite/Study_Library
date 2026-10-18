---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/lakehouse_integrations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakehouse-integrations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Integrations

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakehouse-integrations)

<!-- explainer:start -->
> **From Microsoft Learn** - Integrate Lakebase Postgres with Unity Catalog, synced tables, Change Data Feed, AI agents, Feature Store, and Lakebase Search.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakehouse-integrations](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/lakehouse-integrations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Connect Lakebase to the rest of Azure Databricks: register databases in Unity Catalog for governance, serve lakehouse data through Postgres for low-latency reads, feed Postgres changes back to the lakehouse, and use Lakebase as a backend for AI agents, feature serving, and search. For the architecture behind these integrations, see [LTAP architecture](<ltap_overview/_index.md>).

| Integration | Description |
| --- | --- |
| [Register database in Unity Catalog](<register_uc/_index.md>) | Register your Lakebase database in Unity Catalog for unified governance and cross-source queries. |
| [Serve data with synced tables](<sync_tables/_index.md>) | Sync Unity Catalog table data into Lakebase to serve it to applications at low latency. |
| [Lakebase Change Data Feed](<lakebase_cdf/_index.md>) | Store row-level changes from Lakebase Postgres tables as Unity Catalog Delta tables for downstream pipelines, audit, and external consumers. |
| [Agent state and memory](<state_management.md>) | Persist agent state and memory in Lakebase so AI agents built with LangGraph or the OpenAI Agents SDK retain context across sessions. |
| [Feature Store and Model Serving](<feature_store.md>) | Serve ML features at low latency from Lakebase for models deployed with Databricks Model Serving. |
| [Lakebase Search](<lakebase_search/_index.md>) | Add hybrid vector and keyword search to your project using the `lakebase_vector` and `lakebase_text` extensions. |

## Additional resources

- [LTAP architecture](<ltap_overview/_index.md>)
- [Connect to your database](<connect.md>)
- [Query your data](<query_data.md>)
