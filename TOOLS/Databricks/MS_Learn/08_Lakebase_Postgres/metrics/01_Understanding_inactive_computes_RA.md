---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/metrics/01_Understanding_inactive_computes_RA"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/metrics"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Metrics dashboard - Understanding inactive computes + RAM

[← overview](<_index.md>) · [CPU →](<02_CPU.md>) · section 1/5 of [Metrics dashboard](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Monitor system and database metrics for your Lakebase Postgres project using the metrics dashboard.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/metrics](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/metrics); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Understanding inactive computes

If graphs are not showing any data, your compute may be inactive due to [scale to zero](<../scale_to_zero.md>).

When a compute is inactive, metric values drop to 0 because an active compute is required to report data. Inactive periods appear as a diagonal line pattern in the graphs.

If graphs display no data, try selecting a different time period or return later after more usage data has been collected.

![RAM metrics graph](<../../_media/metric_ram_e91783_5d15e7.png>)

The **RAM** graph shows allocated RAM and usage over time for the selected compute.

It includes the following metrics:

**Allocated**: The amount of allocated RAM.

RAM is allocated according to the size of your compute or your [autoscaling](<../autoscaling.md>) configuration. With autoscaling, allocated RAM increases and decreases as your compute scales up and down in response to load. If scale to zero is enabled and your compute transitions to an idle state after inactivity, allocated RAM drops to 0.

**Used**: The amount of RAM used.

The graph plots a line showing RAM usage. If the line regularly reaches the maximum allocated RAM, consider increasing your compute size. For compute size options, see [Compute sizing](<../manage_computes/_index.md>).

**Cached**: The amount of data cached in memory by previous queries and operations.
