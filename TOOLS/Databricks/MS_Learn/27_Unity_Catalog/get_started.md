---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/get_started"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/get-started"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Get started with Unity Catalog

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/get-started)

<!-- explainer:start -->
> **From Microsoft Learn** - Get started with Unity Catalog in Azure Databricks. Set up a new workspace or upgrade an existing workspace to Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/get-started](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/get-started); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Unity Catalog is the unified governance layer for data and AI in Azure Databricks. It provides centralized access control, lineage, auditing, and data discovery across your workspaces. See [What is Unity Catalog?](<unity_catalog.md>).

Unity Catalog is automatically enabled for all Azure Databricks workspaces created after November 9, 2023. If your workspace already has Unity Catalog enabled, follow the setup tutorial. If your workspace predates Unity Catalog or was not enabled at creation, follow the upgrade guide.

| Guide | Description |
| --- | --- |
| [Unity Catalog setup guide](<setup_uc/_index.md>) | For workspaces with Unity Catalog already enabled. Configure admin roles, users, compute, permissions, and catalogs. |
| [Upgrade to Unity Catalog](<upgrade/_index.md>) | For existing workspaces not yet on Unity Catalog. Enable Unity Catalog and migrate your data. |

## Extend your Unity Catalog setup

After your workspace is set up, you can apply more advanced governance capabilities to your data and AI workflows.

### Attribute-based access control

[Attribute-based access control (ABAC)](<abac.md>) lets you define dynamic, fine-grained access policies based on attributes of the data and the user accessing it. Instead of managing permissions table by table, you write policies that automatically enforce row-level filtering and column-level masking. For example, you can hide sensitive columns from users outside a specific region or mask PII for non-privileged roles.

![ABAC column masking in action](<../_media/abac_column_masking_results_5b73cc_067140.png>)

### Data classification

[Data classification](<data_classification/_index.md>) uses an agent to automatically scan your catalog and tag sensitive data such as PII, financial information, and credentials. After classification, tags can integrate directly with ABAC policies, allowing you to apply governance controls based on what the data actually contains rather than managing access object by object.

![Data classification results](<../_media/data_classification_results_page_31101a_7fb741.png>)

### Data quality monitoring

[Data quality monitoring](<data_quality_monitoring.md>) provides anomaly detection across all tables in a schema and data profiling at the table level. Anomaly detection automatically monitors freshness and completeness using historical data patterns, surfacing issues without manual configuration. Data profiling captures statistical distributions over time, enabling you to track data integrity and set alerts for unexpected changes.

![Data quality monitoring dashboard](<../_media/metastore_data_quality_dashboard_781bf3_1a1e06.png>)

### Data lineage

[Data lineage](<data_lineage/_index.md>) automatically captures how data flows across tables, notebooks, jobs, and pipelines — down to the column level. You can trace the origin of any column, see what downstream assets depend on it, and understand the full impact of a schema change before making it.

![Column-level data lineage](<../_media/uc_column_lineage_c0fc26_dbcc40.png>)

### AI governance with Unity Gateway

[Unity Gateway](<../28_AI_governance/ai_gateway.md>) extends Unity Catalog governance to AI. It provides enterprise governance for LLM endpoints, agents, and MCP servers, allowing you to implement access control, audit logging, and observability across all AI interactions in a unified UI.

For a complete overview of Unity Catalog capabilities, see [What is Unity Catalog?](<unity_catalog.md>). For governance best practices, see [Unity Catalog best practices](<best_practices_4be761/_index.md>).
