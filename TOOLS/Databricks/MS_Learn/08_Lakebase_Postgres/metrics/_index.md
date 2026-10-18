---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/metrics"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/metrics"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Metrics dashboard

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/metrics)

<!-- explainer:start -->
> **From Microsoft Learn** - Monitor system and database metrics for your Lakebase Postgres project using the metrics dashboard.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/metrics](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/metrics); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Metrics dashboard in the Lakebase App provides graphs for monitoring system and database metrics. To open it, click **Monitoring** in the Lakebase App sidebar, then select the **Metrics** tab. Observable metrics include RAM usage, CPU usage, connection counts, database size, deadlocks, row operations, replication delays, cache performance, and working set size.

![Lakebase Metrics dashboard view](<../../_media/metrics_dashboard_6842e9_7b2baa.png>)

The dashboard displays metrics for the selected branch and compute. Use the drop-down menus to view metrics for a different branch or compute. You can select from predefined time periods (**Last hour**, **Last day**, **Last 7 days**) or choose **Other** for additional options (**Last 3 hours**, **Last 6 hours**, **Last 12 hours**, **Last 2 days**, or **Custom**). Use the **Refresh** button to update the displayed metrics.

## Sections (read in order)

1. [Understanding inactive computes + RAM](<01_Understanding_inactive_computes_RA.md>)
2. [CPU](<02_CPU.md>)
3. [Postgres connections count](<03_Postgres_connections_count.md>)
4. [Compute cache hit rate](<04_Compute_cache_hit_rate.md>)
5. [Working set size](<05_Working_set_size.md>)
