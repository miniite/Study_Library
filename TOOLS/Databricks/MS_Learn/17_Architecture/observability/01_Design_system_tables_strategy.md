---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/observability/01_Design_system_tables_strategy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/observability"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 9: Design observability strategy - Design system tables strategy

[← overview](<_index.md>) · [Design job and pipeline monitoring strategy →](<02_Design_job_and_pipeline_monitoring.md>) · section 1/8 of [Phase 9: Design observability strategy](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Design observability and monitoring strategies to ensure operational excellence for your Azure Databricks deployment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/observability](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/observability); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

System tables are a Azure Databricks-hosted analytical store of your account's operational data. They provide historical observability across your account for usage, performance, costs, security, and compliance monitoring.

**System tables capabilities**

- **Billing and usage**: Monitor costs, DBU consumption, and usage patterns across workspaces.
- **Audit logs**: Track workspace activities, access patterns, and compliance events.
- **Query history**: Analyze query performance, execution patterns, and optimization opportunities.
- **Job runs**: Monitor job execution history, success rates, and failure patterns.
- **Data lineage**: Track data dependencies and understand impact of schema changes.
- **Cluster events**: Monitor cluster creation, termination, and resource utilization.

**System tables use cases**

- **Cost optimization**: Identify expensive queries, underutilized clusters, and opportunities to reduce costs.
- **Security monitoring**: Audit access patterns, identify anomalies, and enforce compliance.
- **Performance analysis**: Analyze query patterns, identify bottlenecks, and optimize workloads.
- **Capacity planning**: Forecast resource needs based on historical usage trends.
- **Data governance**: Track data lineage, monitor access patterns, and ensure compliance.

**Best practices for system tables**

- Enable system tables for all metastores to capture comprehensive usage data.
- Create dashboards and alerts based on system tables for proactive monitoring.
- Query system tables regularly to identify optimization opportunities.
- Combine system tables with audit logs for comprehensive governance reporting.
- Document key metrics and thresholds for operational monitoring.
- Use system tables to identify unused resources and reduce costs.

**Example monitoring queries**

- Top 10 most expensive queries by cluster cost.
- Failed jobs by workspace and user.
- Unused clusters running for more than 24 hours.
- Most frequently accessed tables and volumes.
- Data lineage for critical production tables.

For comprehensive system tables documentation and query examples, see [System tables reference](<../../25_Administration/system_tables/_index.md>).
