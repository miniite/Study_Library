---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/observability/06_Design_third_party_monitoring_inte"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/observability"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 9: Design observability strategy - Design third-party monitoring integration strategy

[← Design model monitoring strategy](<05_Design_model_monitoring_strategy.md>) · [Observability recommendations →](<07_Observability_recommendations.md>) · section 6/8 of [Phase 9: Design observability strategy](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Design observability and monitoring strategies to ensure operational excellence for your Azure Databricks deployment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/observability](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/observability); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Integrate Azure Databricks with external monitoring solutions for centralized observability across your entire infrastructure. Design your integration strategy based on existing monitoring tools, operational requirements, and team expertise.

**Third-party integration patterns**

- **Centralized monitoring**: Forward Azure Databricks metrics and logs to centralized monitoring platforms.
- **Multi-cloud observability**: Use cloud-agnostic tools to monitor Azure Databricks across multiple clouds.
- **Custom dashboards**: Build unified dashboards combining Azure Databricks and external system metrics.
- **Alerting integration**: Route Azure Databricks alerts through existing incident management systems.
- **Compliance reporting**: Aggregate logs for compliance and audit requirements.

**Integration options**

- **Datadog**: Monitor cluster metrics, job runs, and application logs with Datadog integration.
- **Prometheus**: Export cluster metrics to Prometheus for time-series monitoring and alerting.

- **Azure Monitor**: Forward logs to Azure Log Analytics for Azure Azure Databricks deployments.
- **Azure Sentinel**: Integrate audit logs with Azure Sentinel for security monitoring.

**Best practices for third-party integrations**

- Use standard integrations (for example, Datadog, Prometheus) where available.
- Forward logs to centralized logging platforms for long-term retention.
- Correlate Azure Databricks metrics with infrastructure metrics for root cause analysis.
- Implement consistent tagging across Azure Databricks and external systems.
- Test alert routing and escalation procedures regularly.
