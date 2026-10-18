---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/best_practices_84e801/03_3_Design_workloads_for_performance"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/performance-efficiency/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for performance efficiency - 3. Design workloads for performance - Understand your data ingestion and access patterns

[← 2. Use serverless architectures](<02_2_Use_serverless_architectures.md>) · [3. Design workloads for performance - Use parallel computation where it is beneficial →](<04_3_Design_workloads_for_performance.md>) · section 3/19 of [Best practices for performance efficiency](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/19)** - Best practices for performance efficiency on Azure Databricks: scale vertically and horizontally, right-size compute, cache data, and tune queries for throughput.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/performance-efficiency/best-practices](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/performance-efficiency/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

From a performance perspective, data access patterns - such as “aggregations versus point access” or “scan versus search” - behave differently depending on the data size. Large files are more efficient for scan queries, and smaller files are better for searches, because you need to read less data to find the specific row(s).

For ingestion patterns, it is common to use DML statements. DML statements are most performant when the data is clustered, and you can simply isolate the section of data. It is important to keep the data clustered and isolatable during ingestion: consider keeping a natural time sort order and apply as many filters as possible to the ingest target table. For append-only and overwrite ingestion workloads, there isn't much to consider because it's a relatively cheap operation.

The ingestion and access patterns often point to an obvious data layout and clustering. If not, decide what is more important to your business and focus on how to better achieve that goal.
