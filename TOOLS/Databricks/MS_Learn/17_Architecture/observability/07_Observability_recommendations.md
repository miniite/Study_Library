---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/observability/07_Observability_recommendations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/observability"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 9: Design observability strategy - Observability recommendations

[← Design third-party monitoring integration strategy](<06_Design_third_party_monitoring_inte.md>) · [Phase 9 outcomes →](<08_Phase_9_outcomes.md>) · section 7/8 of [Phase 9: Design observability strategy](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Design observability and monitoring strategies to ensure operational excellence for your Azure Databricks deployment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/observability](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/observability); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Recommended**

- Enable system tables for all metastores to capture comprehensive usage data.
- Create dashboards based on system tables for cost, performance, and security monitoring.
- Configure job and pipeline monitoring with alerts for critical failures.
- Enable Spark monitoring (query profile, Spark UI) for performance troubleshooting.
- Create Lakehouse Monitoring for critical production tables (gold layer).
- Monitor model serving endpoints for latency, throughput, and error rates.
- Integrate with third-party monitoring solutions for centralized observability.
- Define SLAs and alert thresholds for critical workloads.
- Document runbooks for common operational scenarios.

**Evaluate based on requirements**

- Balance monitoring granularity with operational overhead and costs.
- Consider third-party integrations only if centralized monitoring is required.
- Evaluate real-time alerting vs batch monitoring based on SLA requirements.
- Consider data quality monitoring costs (for example, storage, compute) for large tables.
- Test alert fatigue by starting with conservative thresholds and refining over time.
