---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/observability/02_Design_job_and_pipeline_monitoring"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/observability"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 9: Design observability strategy - Design job and pipeline monitoring strategy

[← Design system tables strategy](<01_Design_system_tables_strategy.md>) · [Design Spark performance monitoring strategy →](<03_Design_Spark_performance_monitorin.md>) · section 2/8 of [Phase 9: Design observability strategy](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Design observability and monitoring strategies to ensure operational excellence for your Azure Databricks deployment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/observability](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/observability); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Monitor job and pipeline execution to ensure data pipelines run successfully and identify failures quickly. Design your monitoring strategy based on workload criticality, SLAs, and operational requirements.

**Job monitoring patterns**

- **Real-time alerting**: Configure email notifications or webhooks for critical job failures.
- **Trend analysis**: Use Workflow and Pipelines Monitoring page to track job run history and identify patterns.
- **Anomaly detection**: Set up SQL alerts to monitor job duration anomalies or repeated failures.
- **SLA monitoring**: Define SLAs for critical jobs and alert when jobs exceed expected runtimes.
- **Dependency tracking**: Monitor job dependencies and upstream failures that impact downstream workloads.

**Pipeline monitoring considerations**

- **Lakeflow pipelines observability**: Monitor pipeline run status, data quality expectations, and lineage.
- **Incremental processing**: Track checkpoint information and incremental processing metrics.
- **Data freshness**: Monitor pipeline latency and ensure data arrives within SLA windows.
- **Error handling**: Design retry strategies and dead-letter queues for failed records.

**Best practices for job monitoring**

- Configure email notifications or webhooks for critical job failures.
- Monitor jobs using system tables (`system.workflow.job_runs`, `system.workflow.task_runs`).
- Set up SQL alerts to monitor job duration anomalies or repeated failures.
- Define SLAs for critical jobs based on business requirements.
- Implement runbook automation for common failure scenarios.
- Review job performance trends regularly and optimize slow-running jobs.

For detailed job monitoring configuration, see [Monitor Lakeflow Jobs](<../../07_Data_Engineering/monitor/_index.md>).

For Lakeflow pipelines observability, see [Monitor pipelines](<../../07_Data_Engineering/observability.md>).
