---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/metrics/02_CPU"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/metrics"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Metrics dashboard - CPU

[← Understanding inactive computes + RAM](<01_Understanding_inactive_computes_RA.md>) · [Postgres connections count →](<03_Postgres_connections_count.md>) · section 2/5 of [Metrics dashboard](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Monitor system and database metrics for your Lakebase Postgres project using the metrics dashboard.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/metrics](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/metrics); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

![CPU metrics graph](<../../_media/metric_cpu_8b4a2f_5a0f27.png>)

The **CPU** graph shows allocated CPU and usage over time for the selected compute.

**Allocated**: The amount of allocated CPU.

CPU is allocated according to the size of your compute or your [autoscaling](<../autoscaling.md>) configuration. With autoscaling, allocated CPU increases and decreases as your compute scales up and down in response to load. If scale to zero is enabled and your compute transitions to an idle state after inactivity, allocated CPU drops to 0.

**Used**: The amount of CPU used, in Compute Units (CU).

If the plotted line regularly reaches the maximum allocated CPU, consider increasing your compute size. For compute size options, see [Compute sizing](<../manage_computes/_index.md>).
