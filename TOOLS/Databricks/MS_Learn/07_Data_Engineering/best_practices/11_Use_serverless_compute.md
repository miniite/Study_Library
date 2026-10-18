---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/best_practices/11_Use_serverless_compute"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for Lakeflow pipelines - Use serverless compute

[← Monitor your pipelines](<10_Monitor_your_pipelines.md>) · [Organize pipelines with the medallion architecture →](<12_Organize_pipelines_with_the_medall.md>) · section 11/12 of [Best practices for Lakeflow pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/12)** - Recommended Lakeflow pipelines patterns: dataset types, declarative CDC, expectations, parameters, streaming, performance, CI/CD, and medallion architecture.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/](https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks recommends serverless compute for new pipelines. With serverless, there's no manual cluster configuration; Databricks manages the infrastructure automatically. Serverless pipelines use enhanced autoscaling that can scale both horizontally (more executors) and vertically (larger executor size) in response to workload demands. Serverless pipelines always use Unity Catalog, so governance and lineage tracking are built in by default.

Serverless is also required for [incremental refresh](<../incremental_refresh/_index.md>) of materialized views. On classic compute, materialized views are always fully recomputed, which increases refresh costs. If incremental refresh matters for your workload, use serverless compute.

For a comparison of serverless and classic compute, see [Serverless vs. classic compute for pipelines](<../serverless_vs_classic_compute.md>). For more information about serverless, see [Configure a serverless pipeline](<../serverless.md>).
