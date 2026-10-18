---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/best_practices/05_Choose_between_triggered_and_conti"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for Lakeflow pipelines - Choose between triggered and continuous pipeline mode

[← Parameterize your pipelines](<04_Parameterize_your_pipelines.md>) · [Use liquid clustering for data layout →](<06_Use_liquid_clustering_for_data_lay.md>) · section 5/12 of [Best practices for Lakeflow pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/12)** - Recommended Lakeflow pipelines patterns: dataset types, declarative CDC, expectations, parameters, streaming, performance, CI/CD, and medallion architecture.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/](https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Triggered mode** processes all available data and then stops. It's the right choice for the vast majority of pipelines: those that run on a schedule (hourly, daily, or on demand) and don't require sub-minute data freshness.

**Continuous mode** keeps the cluster running and processes new data as it arrives. It's appropriate only when your use case requires latency in the seconds-to-minutes range. Because continuous mode requires an always-on cluster, it's significantly more expensive than triggered mode.

**Real-time mode** builds on continuous mode to achieve sub-second, millisecond-range latency for operational workloads such as fraud detection or real-time personalization. It requires additional configuration and compute planning. See [Use real-time mode in Lakeflow pipelines](<../real_time/_index.md>).

For more information, see [Triggered vs. continuous pipeline mode](<../pipeline_mode.md>) and [Configure pipelines](<../configure_pipeline/_index.md>).
