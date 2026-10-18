---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/best_practices_84e801/12_3_Design_workloads_for_performance"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/performance-efficiency/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for performance efficiency - 3. Design workloads for performance - Use caching

[← 3. Design workloads for performance - Understand your hardware and workload type](<11_3_Design_workloads_for_performance.md>) · [3. Design workloads for performance - Use compaction →](<13_3_Design_workloads_for_performance.md>) · section 12/19 of [Best practices for performance efficiency](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 12/19)** - Best practices for performance efficiency on Azure Databricks: scale vertically and horizontally, right-size compute, cache data, and tune queries for throughput.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/performance-efficiency/best-practices](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/performance-efficiency/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Caching stores frequently accessed data in a faster medium, reducing the time required to retrieve it compared to accessing the original data source. This results in lower latency and faster response times, which can significantly improve an application's overall performance and user experience. By minimizing the number of requests to the original data source, caching helps reduce network traffic and data transfer costs. This efficiency gain can be particularly beneficial for applications that rely on external APIs or pay-per-use databases. It can help spread the load more evenly across the system, preventing bottlenecks and potential downtime.

There are several types of caching available in Azure Databricks. Here are the characteristics of each type:

- **Use disk cache**

  The [disk cache](<../../21_Tables/disk_cache.md>) (formerly known as “Delta cache”) stores copies of remote data on the local disks (for example, SSD) of the virtual machines. It can improve the performance for a wide range of queries but cannot be used to store the results of arbitrary subqueries. The disk cache automatically detects when data files are created or deleted and updates its contents accordingly. The recommended (and easiest) way to use disk caching is to choose a worker type with SSD volumes when configuring your cluster. Such workers are enabled and configured for disk caching.
- **Avoid Spark Caching**

  The [Spark cache](https://spark.apache.org/docs/latest/sql-performance-tuning.html#caching-data-in-memory) (by using `.persist()` and `.unpersist()`) can store the result of any subquery data and data stored in formats other than Parquet (such as CSV, JSON, and ORC). However, using incorrect locations in a query can consume all available memory and significantly slow down queries. As a rule of thumb, [avoid Spark caching](<../../21_Tables/best_practices.md#spark-cache>).
- **Query Result Cache**

  Per cluster [caching of query results](<../../09_Data_warehousing/query_caching.md>) for all queries through SQL warehouses. To benefit from query result caching, focus on deterministic queries that for example, don't use predicates such as `= NOW()`. When a query is deterministic, and the underlying data is in Delta format and unchanged, SQL Warehouses will return the result directly from the query result cache.
- **Databricks SQL UI caching**

  Per user caching of all query results in the [Databricks SQL UI](<../../09_Data_warehousing/queries.md>).
