---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/observability_telemetry_reference"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/observability-telemetry-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakebase telemetry in system tables

**Learn page, split into 11 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/observability-telemetry-reference)

<!-- explainer:start -->
> **From Microsoft Learn** - Reference for the telemetry Lakebase captures into the system.lakebase system tables: how capture works, who can read it, and every table and column.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/observability-telemetry-reference](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/observability-telemetry-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To use it, a workspace admin must turn on **Lakebase Observability in System Tables** from the **Previews** page. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).

Lakebase captures its observability telemetry into the `system.lakebase` schema, starting with advanced Postgres signals. Capture is automatic. With that preview enabled, telemetry lands in these tables while a project's compute runs. There is no configuration to create, no destination to choose, and no credentials to provide. [Insights](<../observability_ai_insights.md>) and [Genie](<../lakebase_genie.md>) read the same tables, and you can query them with any Azure Databricks tool.

Note

Table and column names might change before general availability.

## Sections (read in order)

1. [Requirements + What gets captured](<01_Requirements_What_gets_captured.md>)
2. [Access](<02_Access.md>)
3. [Columns common to every table](<03_Columns_common_to_every_table.md>)
4. [Session activity](<04_Session_activity.md>)
5. [Query plans](<05_Query_plans.md>)
6. [Query statistics](<06_Query_statistics.md>)
7. [Schema changes](<07_Schema_changes.md>)
8. [Postgres logs](<08_Postgres_logs.md>)
9. [Compute metrics](<09_Compute_metrics.md>)
10. [Database metrics](<10_Database_metrics.md>)
11. [Limitations](<11_Limitations.md>)
