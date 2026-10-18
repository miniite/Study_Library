---
id: "TOOLS/Databricks/MS_Learn/25_Administration/jobs_cost"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/jobs-cost"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor job costs & performance with system tables

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/jobs-cost)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use the lakeflow system tables and billing system tables to monitor the cost of jobs in your account.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/jobs-cost](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/jobs-cost); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article provides examples of how to use system tables to monitor the cost and performance of Lakeflow Jobs and Pipelines in your account.

These queries only calculate costs for jobs run on jobs compute and serverless compute. Jobs run on SQL warehouses and all-purpose compute are not billed as jobs and are thus excluded from cost attribution.

Note

These queries won't return records from workspaces outside your current workspace's cloud region. To monitor job costs from workspaces outside your current region, run these queries in a workspace deployed in that region.

## Sections (read in order)

1. [Requirements + Lakeflow monitoring dashboard](<01_Requirements_Lakeflow_monitoring_d.md>)
2. [Cost observability queries](<02_Cost_observability_queries.md>)
3. [Operational health queries](<03_Operational_health_queries.md>)
