---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/unity_catalog"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is Unity Catalog?

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use Unity Catalog to perform unified data governance for data and AI assets across Azure Databricks workspaces.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Unity Catalog is the unified governance layer for data and AI built into Azure Databricks. When enabled for a workspace, Unity Catalog operates beneath every data and AI interaction in your workspaces automatically: enforcing access control when you query a table or call a model, tracking lineage as data and AI assets are used, logging activity for auditing, and more. You work with the objects Unity Catalog governs through [Catalog Explorer](<../06_Data_guides/catalog_explorer.md>), SQL, the Azure Databricks CLI, and REST APIs.

Unity Catalog is automatically enabled for all Azure Databricks workspaces created after November 9, 2023.

- To verify that Unity Catalog is enabled and set up properly for your workspace, see [Unity Catalog setup guide](<setup_uc/_index.md>).
- If your workspace was created before November 9, 2023, see [Upgrade an Azure Databricks workspace to Unity Catalog](<upgrade/_index.md>).

Unity Catalog is also available as an open-source implementation. See [the announcement blog](https://www.databricks.com/blog/open-sourcing-unity-catalog) and the public [Unity Catalog GitHub repo](https://github.com/unitycatalog/unitycatalog/blob/main/README.md).

## The Unity Catalog object model

Every asset you govern in Unity Catalog is modeled as a **securable object**, an object on which you can grant permissions to users, service principals, or groups. Data and AI assets such as tables, views, volumes, functions, models, and services (model services and MCP services) follow a three-level namespace (`catalog.schema.object`). Tables and volumes can be **managed**, where Unity Catalog handles both governance and the underlying file storage lifecycle, or **external**, where Unity Catalog handles governance only. Other objects, such as storage credentials, external locations, connections, and shares, sit directly under the metastore.

![Unity Catalog object model diagram](<../_media/object_hierarchy_446fae_e5164d.png>)

The following pages explain core Unity Catalog concepts and workflows in more detail.

| Topic | Description |
| --- | --- |
| [Securable objects](<securable_objects/_index.md>) | Learn about each object type in the Unity Catalog hierarchy and how permissions apply to them. |
| [Managed versus external assets](<managed_versus_external.md>) | Understand the difference between managed and external tables and volumes, and when to use each. |
| [Requirements and limitations](<requirements.md>) | Review compute requirements, supported file formats, naming constraints, and known limitations. |

## Unity Catalog capabilities

Unity Catalog provides built-in tools for governing every dimension of your data and AI environment. The following topics cover the major capability areas.

| Topic | Description |
| --- | --- |
| [Access control](<access_control.md>) | Manage who can access what using privileges, attribute-based policies, row and column filters, and workspace bindings. |
| [Discovery](<../06_Data_guides/catalog_explorer.md>) | Interact with securable objects using Catalog Explorer, the Azure Databricks UI for discovering and managing data and AI assets registered in Unity Catalog. |
| [Lineage](<data_lineage/_index.md>) | Automatically track how data and AI assets flow and connect, from source data through to models, services, and dashboards. |
| [Auditing](<../25_Administration/audit_logs.md>) | Maintain a complete record of all data access and system activity using the audit log system table. |
| [Data classification](<data_classification/_index.md>) | Automatically classify and tag sensitive data in your catalog. |
| [Data quality monitoring](<data_quality_monitoring.md>) | Proactively track data health with built-in profiling and alerts that catch anomalies before they reach downstream consumers. |
| [Data sharing](<../10_Data_sharing/opensharing/_index.md>) | Securely share live data and AI assets across organizations and clouds using the open OpenSharing protocol. |
| [AI governance](<../28_AI_governance/ai_gateway.md>) | Govern AI assets and AI traffic using Unity Catalog and AI Gateway. |

## Get started

The following resources help you get started with Unity Catalog. If your workspace was created after November 9, 2023, it is automatically enabled with Unity Catalog.

| Topic | Description |
| --- | --- |
| [Get started with Unity Catalog](<get_started.md>) | Check if Unity Catalog is already enabled for your workspace, and configure your first catalog, schema, and data access controls. |
| [Upgrade to Unity Catalog](<upgrade/_index.md>) | Learn how to upgrade a workspace that is not yet using Unity Catalog. |
| [AI governance guide](<ai_governance.md>) | Set up governance for your AI assets, AI traffic, and AI service behavior. |

## Additional resources

- [Data governance with Unity Catalog](<data_governance.md>)
- [Unity Catalog best practices](<best_practices_4be761/_index.md>)
