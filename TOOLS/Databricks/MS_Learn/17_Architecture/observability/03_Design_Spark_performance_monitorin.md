---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/observability/03_Design_Spark_performance_monitorin"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/observability"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 9: Design observability strategy - Design Spark performance monitoring strategy

[← Design job and pipeline monitoring strategy](<02_Design_job_and_pipeline_monitoring.md>) · [Design data quality monitoring strategy →](<04_Design_data_quality_monitoring_str.md>) · section 3/8 of [Phase 9: Design observability strategy](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Design observability and monitoring strategies to ensure operational excellence for your Azure Databricks deployment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/observability](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/observability); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Monitor Spark job performance to identify bottlenecks such as skew, spill, long-running tasks, and memory or I/O issues. Design your Spark monitoring approach based on compute type and performance requirements.

### Query profile for serverless and SQL warehouses

For serverless compute and SQL warehouses, use query profile to analyze and optimize query performance. Query profile provides detailed execution plans, stage-level metrics, and optimization recommendations.

**Query profile capabilities**

- Visualize query execution plans with stage-level metrics.
- Identify expensive operations (for example, sorts, joins, aggregations).
- Analyze data skew and partition imbalance.
- Review optimization recommendations from the query optimizer.
- Compare query performance across runs.

**Best practices for query profile**

- Review query profile for slow queries to identify optimization opportunities.
- Focus on stages with high execution time or data skew.
- Implement suggested optimizations such as partition pruning and broadcast joins.
- Monitor query performance after optimization to measure improvement.

### Spark UI for classic compute

For classic compute clusters, use the Spark UI to identify performance bottlenecks and resource constraints. The Spark UI provides detailed metrics on executors, stages, tasks, and storage.

**Spark UI capabilities**

- Monitor stage execution time and task distribution.
- Identify data skew by analyzing task duration variance.
- Track memory usage and spill metrics.
- Review executor metrics (for example, CPU, memory, disk I/O).
- Analyze shuffle read/write patterns.

**Best practices for Spark UI**

- Enable cluster log delivery to cloud storage for long-term log retention.
- Monitor cluster metrics (for example, CPU, memory, disk I/O) to identify resource constraints.
- Review Spark event logs to troubleshoot slow jobs and optimize configurations.
- Focus on stages with high shuffle or spill to reduce memory pressure.
- Optimize partition sizes to reduce task skew.

For query profile documentation, see [Query profile](<../../09_Data_warehousing/query_profile/_index.md>).

For Spark UI troubleshooting guidance, see [Apache Spark overview](<../../22_Apache_Spark/spark.md>).
