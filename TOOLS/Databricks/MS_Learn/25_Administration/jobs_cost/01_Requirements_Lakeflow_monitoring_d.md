---
id: "TOOLS/Databricks/MS_Learn/25_Administration/jobs_cost/01_Requirements_Lakeflow_monitoring_d"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/jobs-cost"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor job costs & performance with system tables - Requirements + Lakeflow monitoring dashboard

[← overview](<_index.md>) · [Cost observability queries →](<02_Cost_observability_queries.md>) · section 1/3 of [Monitor job costs & performance with system tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how to use the lakeflow system tables and billing system tables to monitor the cost of jobs in your account.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/jobs-cost](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/jobs-cost); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

To access these system tables, users must either:

- Be both a metastore admin and an account admin, or
- Have `USE` and `SELECT` permissions on the system schemas. See [Grant access to system tables](<../system_tables/_index.md>).

The following dashboard uses system tables to provide you with comprehensive monitoring of your Lakeflow Jobs & Pipelines and operational health. It includes common use cases such as performance tracking, failure monitoring, and resource utilization.

![Lakeflow observability dashboard](<../../_media/jobs_costs_dashboard_skus_a1a1c9_27af33.png>)

![Lakeflow observability dashboard jobs overview](<../../_media/jobs_costs_dashboard_jobs_overview_3f861_9fcbdf.png>)

![Lakeflow observability dashboard expensive resources](<../../_media/jobs_costs_dashboard_expensive_resources_6588df.png>)

![Lakeflow observability dashboard clusters utilization](<../../_media/jobs_costs_dashboard_clusters_utilizatio_962d1a.png>)

**Import the dashboard**

1. Download the dashboard JSON file from the [Databricks GitHub Repository](https://github.com/databricks/tmm/blob/main/System-Tables-Demo/Lakeflow/LakeFlow%20System%20Tables%20Dashboard%20v0.1.lvdash.json).
2. Import the dashboard into your workspace. For instructions on importing dashboards, see [Import a dashboard file](<../../16_Business_intelligence/import_export.md#import>).
