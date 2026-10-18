---
id: "TOOLS/Databricks/MS_Learn/18_Compute/best_practices/05_Optimize_streaming_workloads"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for serverless compute - Optimize streaming workloads

[← Choose a performance mode](<04_Choose_a_performance_mode.md>) · [Ingesting data from external systems →](<06_Ingesting_data_from_external_syste.md>) · section 5/6 of [Best practices for serverless compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Best practices for serverless compute in Databricks, including performance mode selection, dependency management, networking, and cost monitoring.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/best-practices](https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Serverless compute supports structured streaming with `Trigger.AvailableNow`. Time-based trigger intervals are not supported. For details on supported triggers, code examples, and alternatives for continuous streaming, see the [streaming section](<../migration/04_Update_your_code.md#streaming>) of the migration guide.

When using `Trigger.AvailableNow`, each trigger processes all available data in the source, which can result in larger micro-batches than a time-based trigger would. To prevent out-of-memory errors and maintain predictable performance, limit the amount of data processed per micro-batch by setting `maxFilesPerTrigger` or `maxBytesPerTrigger`.

For a decision guide that maps streaming use cases to the right serverless product, see [Streaming on serverless compute](<../streaming/_index.md>).

## Debug serverless workloads

The Spark UI is not available in serverless compute. Instead, use the [query profile](<../../09_Data_warehousing/query_profile/_index.md>) to analyze query performance and troubleshoot workloads. The query profile provides detailed execution information and is accessible from the query history in the Azure Databricks UI.
