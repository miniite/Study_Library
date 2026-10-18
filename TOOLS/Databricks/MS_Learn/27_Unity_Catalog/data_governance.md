---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/data_governance"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Data governance with Unity Catalog

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/)

<!-- explainer:start -->
> **From Microsoft Learn** - Govern the data and AI assets in your Azure Databricks account using Unity Catalog access control, discovery, lineage, classification, and quality monitoring.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Unity Catalog](<unity_catalog.md>) is the unified governance layer for data and AI in Azure Databricks. It provides a single place to control access, discover assets, track lineage, classify sensitive data, and monitor quality across your organization, no matter where your data lives. Unity Catalog governs models, functions, and other AI assets as securable objects, the same way it governs your tables and volumes.

This chapter covers the Unity Catalog capabilities that govern your data and AI assets. The runtime controls for AI, such as routing model traffic, setting guardrails with [service policies](<service_policies/_index.md>), and monitoring AI usage and cost, are covered in [AI governance with Unity Gateway](<../28_AI_governance/ai_gateway.md>). Related security topics, such as authentication, networking, encryption, and privacy compliance, are covered in [Security and compliance](<../26_Security_compliance/security.md>).

## Start here

The following resources help you understand Unity Catalog, set it up, and follow recommended practices.

| Topic | Description |
| --- | --- |
| [What is Unity Catalog?](<unity_catalog.md>) | Understand the Unity Catalog object model and how it governs data and AI assets. |
| [Get started with Unity Catalog](<get_started.md>) | Set up Unity Catalog and create your first governed assets. |
| [Unity Catalog best practices](<best_practices_4be761/_index.md>) | Follow recommended practices for setting up and managing governance with Unity Catalog. |

## Governance capabilities

The following capabilities cover the major areas of governing data and AI assets with Unity Catalog.

| Capability | Description |
| --- | --- |
| [Access control](<access_control.md>) | Grant and manage fine-grained access to data and AI assets with privileges, attribute-based access control, and row filters and column masks. |
| [Governed tags](<governed_tags/_index.md>) | Define and control the tags used to classify and organize securable objects. |
| [Data discovery](<data_discovery.md>) | Help users find the data and AI assets they need with Catalog Explorer, AI-generated comments, and certified and deprecated tags. |
| [Data and AI lineage](<data_lineage/_index.md>) | Capture and visualize how data flows through your organization, down to the column level, including the models that consume it. |
| [Data classification](<data_classification/_index.md>) | Automatically scan and tag sensitive data, such as PII, across tables in Unity Catalog. |
| [Data quality monitoring](<data_quality_monitoring.md>) | Detect anomalies across a catalog or schema and profile the statistical properties of individual tables. |
| [Auditing](<../25_Administration/audit_logs_05dc40/_index.md>) | Track who accessed your data and what actions they took using audit logs. |
| [Data sharing](<../10_Data_sharing/data_sharing.md>) | Share data and AI assets securely across organizations and platforms with OpenSharing, Clean Rooms, and Databricks Marketplace. |
| [AI governance with Unity Gateway](<../28_AI_governance/ai_gateway.md>) | Govern AI runtime interactions with Unity Gateway, including model services, coding agents, agents, AI traffic, and guardrails. |

Account and metastore admins can see a consolidated summary of the data estate, including asset usage, classification coverage, and data quality, on the [Data page](<../25_Administration/data.md>) in Governance Hub.
