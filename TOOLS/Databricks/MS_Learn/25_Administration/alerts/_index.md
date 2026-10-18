---
id: "TOOLS/Databricks/MS_Learn/25_Administration/alerts"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/alerts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Alert system tables reference

**Learn page, split into 3 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/alerts)

<!-- explainer:start -->
> **From Microsoft Learn** - A reference guide for the alert system tables that track alert configuration and evaluation history.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/alerts](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/alerts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This system table is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

This page includes information on the alert system tables, including an outline of each table's schema. Use these tables to query your workspace [alerts](<../../09_Data_warehousing/alerts.md>) and their evaluation history directly in SQL, so you can audit alert definitions, analyze evaluation trends, and monitor alert workloads at scale.

The `system.alert` schema contains two tables:

- [`system.alert.alerts`](#alerts): The configuration of every alert, including its definition, schedule, evaluation thresholds, subscribers, and lifecycle timestamps.
- [`system.alert.alert_evaluation_history`](#evaluation-history): One row per alert evaluation, capturing the evaluated state, result values, notification delivery status, and error details.

## Sections (read in order)

1. [Requirements + Alert configuration table schema](<01_Requirements_Alert_configuration_t.md>)
2. [Alert evaluation history table schema](<02_Alert_evaluation_history_table_sch.md>)
3. [Sample queries](<03_Sample_queries.md>)
