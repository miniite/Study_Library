---
id: "TOOLS/Databricks/MS_Learn/25_Administration/lineage/03_Entity_metadata_reference"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/lineage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lineage system tables reference - Entity metadata reference

[← Column lineage schema](<02_Column_lineage_schema.md>) · [Lineage system table example →](<04_Lineage_system_table_example.md>) · section 3/6 of [Lineage system tables reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn how view and analyze the table lineage and column lineage system tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/lineage](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/lineage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `entity_metadata` struct has the following schema:

```yaml
job_info:
  job_id: 'string'
  job_run_id: 'string'
dashboard_id: 'string'
legacy_dashboard_id: 'string'
notebook_id: 'string'
sql_query_id: 'string'
dlt_pipeline_info:
  dlt_pipeline_id: 'string'
  dlt_update_id: 'string'
genie_space_id: 'string'
alert_id: 'string'
```

Azure Databricks records lineage events from Lakeflow pipelines, notebooks, jobs, Databricks SQL queries, dashboards, Genie Agents, and alerts. Events from other entities aren't supported.

Multiple values can be populated depending on the event type. For example, a job running a notebook task would populate both `job_info` and `notebook_id`.

If all the values in `entity_metadata` are `null`, it means no Azure Databricks entity was involved in the event. For example, it could be the result of a JDBC query or from a user clicking into the **Sample Data** tab in the Azure Databricks UI.
