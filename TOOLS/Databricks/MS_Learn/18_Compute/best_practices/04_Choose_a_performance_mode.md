---
id: "TOOLS/Databricks/MS_Learn/18_Compute/best_practices/04_Choose_a_performance_mode"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for serverless compute - Choose a performance mode

[← Serverless environment versions](<03_Serverless_environment_versions.md>) · [Optimize streaming workloads →](<05_Optimize_streaming_workloads.md>) · section 4/6 of [Best practices for serverless compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Best practices for serverless compute in Databricks, including performance mode selection, dependency management, networking, and cost monitoring.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/best-practices](https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks serverless compute offers two performance modes that let you balance speed and cost based on your workload type as follows:

- **Performance-optimized mode** (default): Best for interactive workloads that require fast startup times. Azure Databricks keeps a pool of warm compute resources ready to minimize wait time.
- **Standard mode**: Best for automated batch jobs and pipelines that can tolerate longer startup times of 4 to 6 minutes. Standard mode can reduce costs by up to 70% compared to performance-optimized mode. Standard mode is available for Lakeflow Jobs and Lakeflow pipelines, but not for notebooks.

Choose the mode that best matches your workload requirements. For scheduled jobs where startup latency is not critical, Standard mode typically offers the best value. For current pricing details, see the [Databricks pricing page](https://www.databricks.com/product/pricing/jobs).
