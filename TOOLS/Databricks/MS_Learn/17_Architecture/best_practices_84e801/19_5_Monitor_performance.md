---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/best_practices_84e801/19_5_Monitor_performance"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/performance-efficiency/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for performance efficiency - 5. Monitor performance

[← 4. Run performance testing in the scope of development](<18_4_Run_performance_testing_in_the_s.md>) · [overview ↑](<_index.md>) · section 19/19 of [Best practices for performance efficiency](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 19/19)** - Best practices for performance efficiency on Azure Databricks: scale vertically and horizontally, right-size compute, cache data, and tune queries for throughput.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/performance-efficiency/best-practices](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/performance-efficiency/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Configure performance monitoring at deployment

Implement comprehensive performance monitoring during deployment to establish baseline metrics and enable proactive optimization. The following strategies help you monitor performance effectively:

**System tables for performance analysis**: Enable system tables to access performance data for billing, compute, workflows, and queries. Query `system.compute` tables for cluster utilization, `system.workflow` tables for job performance, and `system.query` tables for SQL warehouse query metrics.

**Spark monitoring**: Configure cluster log delivery to persist Spark event logs for historical performance analysis. Analyze Spark event logs to identify long-running stages, data skew, excessive shuffles, and memory pressure.

**Job and pipeline monitoring**: Set up monitoring for Lakeflow Jobs and pipelines to track execution times, resource utilization, and failure patterns. Configure alerts for performance degradation or SLA violations.

**Query performance monitoring**: Enable query history tracking and use query profiles to analyze execution plans. Identify slow queries, missing indexes, and opportunities for query optimization.

For step-by-step performance monitoring setup procedures, see [Phase 9: Design observability strategy](<../observability/_index.md>).

### Monitor query performance

Monitoring query performance helps you understand how resources are being used by different queries. You can identify queries that are running slowly, allowing you to pinpoint performance bottlenecks in your system. You can also identify queries that are consuming significant system resources, potentially leading to instability or downtime. This information helps you optimize resource allocation, reduce waste, and ensure that resources are being used efficiently.

The Databricks Data + AI Platform has various monitoring capabilities (see [Operational Excellence - Set up monitoring, alerting and logging](<../best_practices_32ca30/_index.md>)), some of which can be used for performance monitoring:

- **Query Profile**: Use the [query profile](<../../09_Data_warehousing/query_profile/_index.md>) feature to troubleshoot performance bottlenecks during query execution. It provides visualization of each query task and related metrics such as time spent, number of rows processed, and memory used.
- **SQL Warehouse Monitoring**: [Monitor SQL warehouses](<../../18_Compute/monitor.md>) by viewing live statistics, peak query count charts, running clusters charts, and query history table

### Monitor streaming workloads

Streaming monitoring enables you to analyze data and detect issues as they occur, providing real-time insights into your system's performance and behavior. By analyzing streaming data, you can identify trends, patterns, and opportunities for optimization. This can help you fine-tune your system, improve resource utilization, and reduce costs.

For streaming queries, use the built-in [Structured Streaming monitoring](<../../22_Apache_Spark/stream_monitoring/_index.md>) in the Spark UI or push metrics to external services using the Apache Spark Streaming Query Listener interface.

### Monitor job performance

[Job monitoring](<../../07_Data_Engineering/monitor/_index.md>) helps you identify and address issues in your Lakeflow Jobs, such as failures, delays, or performance bottlenecks. Job monitoring provides insights into job performance, enabling you to optimize resource utilization, reduce wastage, and improve overall efficiency.
