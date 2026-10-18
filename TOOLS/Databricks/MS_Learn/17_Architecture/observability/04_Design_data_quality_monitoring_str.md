---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/observability/04_Design_data_quality_monitoring_str"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/observability"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 9: Design observability strategy - Design data quality monitoring strategy

[← Design Spark performance monitoring strategy](<03_Design_Spark_performance_monitorin.md>) · [Design model monitoring strategy →](<05_Design_model_monitoring_strategy.md>) · section 4/8 of [Phase 9: Design observability strategy](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Design observability and monitoring strategies to ensure operational excellence for your Azure Databricks deployment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/observability](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/observability); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Data quality monitoring ensures production tables meet quality standards and identifies data drift over time. Design your data quality monitoring strategy based on table criticality, data freshness requirements, and regulatory compliance needs.

**Lakehouse Monitoring capabilities**

- **Time-series monitors**: Track data quality metrics across time-based windows for tables with temporal data.
- **Snapshot monitors**: Calculate data quality metrics over all data at a point in time.
- **Statistical profiling**: Monitor column statistics (for example, min, max, mean, stddev, null counts).
- **Data drift detection**: Identify changes in data distributions over time.
- **Anomaly detection**: Alert on unexpected changes in data quality metrics.

**Data quality monitoring patterns**

- **Gold layer monitoring**: Create monitors for all business-critical gold layer tables.
- **Silver layer validation**: Monitor silver layer tables for schema compliance and data quality.
- **Bronze layer checks**: Validate data ingestion completeness and format compliance.
- **Real-time alerting**: Set up alerts for data quality violations or anomalies.
- **Data freshness monitoring**: Monitor pipeline latency and ensure data arrives within SLA windows.

**Best practices for data quality monitoring**

- Create monitors for critical production tables (especially gold layer tables).
- Use time-series monitors for tables with time-based data to track quality trends.
- Use snapshot monitors for tables without time dimensions.
- Set up alerts for data quality violations or anomalies.
- Monitor data freshness to ensure pipelines are running on schedule.
- Document data quality thresholds and escalation procedures.

For comprehensive Lakehouse Monitoring documentation, see [Data quality monitoring](<../../27_Unity_Catalog/data_quality_monitoring.md>).
