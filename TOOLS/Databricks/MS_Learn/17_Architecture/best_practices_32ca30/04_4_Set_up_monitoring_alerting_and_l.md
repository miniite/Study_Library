---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/best_practices_32ca30/04_4_Set_up_monitoring_alerting_and_l"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/operational-excellence/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for operational excellence - 4. Set up monitoring, alerting, and logging

[← 3. Manage capacity and quotas](<03_3_Manage_capacity_and_quotas.md>) · [overview ↑](<_index.md>) · section 4/4 of [Best practices for operational excellence](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Best practices for operational excellence on Azure Databricks: automate build and release, standardize workspaces, manage capacity, and monitor operations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/operational-excellence/best-practices](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/operational-excellence/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Establish monitoring processes

Establishing monitoring processes for a data platform is critical for several reasons. Monitoring processes enable early detection of issues such as data quality problems, performance bottlenecks, and system failures, which can help prevent downtime and data loss. They can help identify inefficiencies in the data platform and optimize costs by reducing waste and improving resource utilization. In addition, monitoring processes can help ensure compliance with regulatory requirements and provide audit trails of data access and usage.

### Use native and external tools for platform monitoring

The Databricks Data + AI Platform has built-in monitoring solutions and integrates external monitoring systems:

- **Platform monitoring using Azure monitoring solutions**

  Monitoring is critical to any production-level solution, and Azure Databricks offers robust functionality for monitoring custom application metrics, streaming query events, and application log messages. Azure Databricks can send this monitoring data to different logging services.

- **Databricks Data Quality Monitoring**

  [Databricks Data Quality Monitoring](<../../27_Unity_Catalog/data_quality_monitoring.md>) allows you to monitor the data quality of all tables in your account. It automatically tracks relevant metrics, detects anomalies, and runs at the same frequency as table updates. Built on the Data + AI Platform, the system learns from your organization's historical trends and metadata to provide smarter, more scalable monitoring and resolution. All results are logged into system tables, enabling you to set up alerts based on detected anomalies and their severity using downstream lineage. In addition to its intelligent capabilities, you can also configure data profiling for individual tables, allowing you to track statistical properties and data distributions of your most important tables over time.
- **System tables for monitoring**

  [System tables](<../../25_Administration/system_tables/_index.md>) provide observability into Databricks usage, performance, and costs across your account. Enable system tables to access comprehensive billing, compute, workflow, and audit data for monitoring and cost optimization. System tables include billing and usage data, cluster and warehouse events, job and task run history, pipeline events, and audit logs. Query system tables to build custom dashboards, set up alerts for failures or cost anomalies, and analyze lineage and access patterns.

  For deployment guidance, see [Design system tables strategy](<../observability/_index.md>).
- **SQL warehouse monitoring**

  Monitoring the SQL warehouse is essential to understand the load profile over time and to manage the SQL warehouse efficiently. With [SQL warehouse monitoring](<../../18_Compute/monitor.md>), you can view information, such as the number of queries handled by the warehouse or the number of clusters allocated to the warehouse.
- **Databricks SQL alerts**

  [Databricks SQL alerts](<../../09_Data_warehousing/alerts.md>) periodically run queries, evaluate defined conditions, and send notifications if a condition is met. You can set up alerts to monitor your business and send notifications when reported data falls outside of expected limits.

  In addition, you can create a Databricks SQL alert based on [a metric from a monitor metrics table](<../../27_Unity_Catalog/monitor_alerts.md>), for example, to get notified when a statistic moves out of a certain range or if data has drifted in comparison to the baseline table.
- **Auto Loader monitoring**

  Auto Loader provides a SQL API for inspecting the state of a stream. With SQL functions, you can find metadata about files that have been discovered by an Auto Loader stream. See [Monitoring Auto Loader](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/production#monitoring).

  With Apache Spark [Streaming Query Listener](<../../22_Apache_Spark/stream_monitoring/_index.md>) interface, Auto Loader streams can be further monitored.
- **Job monitoring**

  [Job monitoring](<../../07_Data_Engineering/monitor/_index.md>) helps you identify and address issues in your Lakeflow Jobs, such as failures, delays, or performance bottlenecks. Job monitoring provides insights into job performance, enabling you to optimize resource utilization, reduce wastage, and improve overall efficiency.

  Configure job alerts to send notifications on failures, delays, or successful completion. Use webhooks to integrate with incident management systems like PagerDuty or Opsgenie. Query `system.workflow.job_runs` and `system.workflow.task_runs` system tables to analyze job performance trends, identify recurring failures, and monitor SLA compliance.

  For deployment guidance on job monitoring configuration, see [Phase 9: Design observability strategy](<../observability/_index.md>).
- **Lakeflow pipelines monitoring**

  An event log is created and maintained for every pipeline. The event log contains all information related to the pipeline, including audit logs, data quality checks, pipeline progress, and data lineage. You can use the event log to track, understand, and [monitor the state of your data pipelines](<../../07_Data_Engineering/observability.md>).
- **Streaming monitoring**

  Streaming is one of the most important data processing techniques for ingestion and analysis. It provides users and developers with low latency and real-time data processing capabilities for analytics and triggering actions. The Databricks Data + AI Platform allows you to [monitor Structured Streaming queries](<../../22_Apache_Spark/stream_monitoring/_index.md>).
- **Spark monitoring**

  Monitor Apache Spark job performance and resource utilization to identify bottlenecks, optimize query execution, and improve cluster efficiency. Enable cluster log delivery to persist Spark event logs to cloud storage for historical analysis. Use the Spark UI to inspect job stages, tasks, storage, and executors during job execution. Analyze Spark event logs to identify long-running stages, data skew, shuffle operations, and memory pressure. Configure Spark metrics to export to external monitoring systems for centralized observability.

  For deployment guidance on Spark monitoring setup, see [Phase 9: Design observability strategy](<../observability/_index.md>).
- **ML and AI monitoring**

  Monitoring the performance of models in production workflows is an important aspect of the AI and ML model lifecycle. Inference tables simplify monitoring and diagnostics for models by continuously logging serving request inputs and responses (predictions) from Model Serving endpoints and saving them into a Delta table in Unity Catalog. You can then use all of the capabilities of the Databricks platform, such as DBSQL queries, notebooks, and data profiling to monitor, debug, and optimize your models.

  - For inference tables on all serving endpoints, see [Log requests and responses for serving endpoints (legacy)](<../../12_Unity_Gateway/inference_tables_serving_endpoints/_index.md>).

  For more details on monitoring model serving, see [Monitor model quality and endpoint health](<../../15_Machine_learning/monitor_diagnose_endpoints.md>).
- **Security monitoring**

  See [Security, compliance, and privacy - Security Monitoring](<../best_practices_260300.md#5-monitor-system-security>).
- **Cost monitoring**

  See [Cost optimization - Monitor and control cost](<../best_practices_79a101/03_3_Monitor_and_control_cost.md#3-monitor-and-control-cost>).

## Additional resources

For step-by-step deployment guidance on implementing operational excellence practices, see:

- [Phase 7: Plan Infrastructure as Code approach](<../iac/_index.md>) - Automate deployments with Terraform and Databricks Asset Bundles
- [Phase 8: Design compute configuration](<../compute/_index.md>) - Configure compute resources and workspace settings
- [Phase 9: Design observability strategy](<../observability/_index.md>) - Deploy comprehensive monitoring and observability
