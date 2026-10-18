---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/setup_uc/08_Next_steps"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/setup-uc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog setup guide - Next steps

[← Setup checklist](<07_Setup_checklist.md>) · [overview ↑](<_index.md>) · section 8/8 of [Unity Catalog setup guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Learn how to set up Unity Catalog in a new Azure Databricks workspace. Configure admin roles, users, compute, and permissions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/setup-uc](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/setup-uc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

With Unity Catalog set up, you can start applying more advanced governance capabilities to your workspace.

### Attribute-based access control

[Attribute-based access control (ABAC)](<../abac.md>) lets you define dynamic, fine-grained access policies based on attributes of the data and the user accessing it. Instead of managing permissions table by table, you write policies that automatically enforce row-level filtering and column-level masking. For example, you can hide sensitive columns from users outside a specific region or mask PII for non-privileged roles.

![ABAC column masking in action](<../../_media/abac_column_masking_results_5b73cc_067140.png>)

### Data classification

[Data classification](<../data_classification/_index.md>) uses an agent to automatically scan your catalog and tag sensitive data such as PII, financial information, and credentials. After classification, tags can integrate directly with ABAC policies, allowing you to apply governance controls based on what the data actually contains rather than managing access object by object.

![Data classification results](<../../_media/data_classification_results_page_31101a_7fb741.png>)

### Data quality monitoring

[Data quality monitoring](<../data_quality_monitoring.md>) provides anomaly detection across all tables in a schema and data profiling at the table level. Anomaly detection automatically monitors freshness and completeness using historical data patterns, surfacing issues without manual configuration. Data profiling captures statistical distributions over time, enabling you to track data integrity and set alerts for unexpected changes.

![Data quality monitoring dashboard](<../../_media/metastore_data_quality_dashboard_781bf3_1a1e06.png>)

### AI governance with Unity Gateway

[Unity Gateway](<../../28_AI_governance/ai_gateway.md>) extends Unity Catalog governance to AI. It provides enterprise governance for LLM endpoints, agents, and MCP servers, allowing you to implement access control, audit logging, and observability across all AI interactions in a unified UI.
