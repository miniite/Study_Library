---
id: "TOOLS/Databricks/MS_Learn/18_Compute/migration/05_Test_your_workloads"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/migration"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate from classic compute to serverless compute - Test your workloads

[← Update your code](<04_Update_your_code.md>) · [Additional resources →](<06_Additional_resources.md>) · section 5/6 of [Migrate from classic compute to serverless compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn how to migrate workloads from classic compute to serverless compute, including prerequisites, code changes, and a phased migration plan.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/migration](https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/migration); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. **Quick compatibility test**: Run the workload on classic compute with **Standard** access mode and Databricks Runtime 14.3 or above. If the run succeeds, the workload can migrate to serverless without any code changes.
2. **A/B comparison** (recommended for production): Run the same workload on classic (control) and serverless (experiment). Diff output tables and verify correctness. Iterate until outputs match.
3. **Temporary configs**: You can temporarily set supported Spark configs during testing. Remove them once stable.

## Choose a performance mode

Serverless jobs and pipelines support two performance modes: standard and performance-optimized. The performance mode you choose depends on your workload requirements.

| Mode | Availability | Startup | Best for |
| --- | --- | --- | --- |
| Standard | Jobs, Lakeflow pipelines | 4-6 minutes | Cost-sensitive batch |
| Performance-optimized | Notebooks, Jobs, Lakeflow pipelines | Seconds | Interactive, latency-sensitive |

## Migrate in phases

1. **New workloads**: Start all new notebooks and jobs on serverless.
2. **Low-risk workloads**: Migrate PySpark/SQL workloads already on standard access mode and Databricks Runtime 14.3 or above.
3. **Complex workloads**: Migrate workloads needing code changes (RDD rewrites, DBFS updates, trigger fixes).
4. **Remaining workloads**: Review periodically as capabilities expand.

## Monitor costs

Serverless billing is based on DBU consumption, not cluster uptime. Validate cost expectations with representative workloads before migrating at scale. For tools and strategies to monitor serverless costs, see [Monitor the cost of serverless compute](<../best_practices/06_Ingesting_data_from_external_syste.md#monitor-the-cost-of-serverless-compute>).
