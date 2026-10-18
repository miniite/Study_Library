---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/manage_provider/02_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-provider"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage OpenSharing providers for data recipients - Requirements

[← Do recipients need to create provider objects?](<01_Do_recipients_need_to_create_provi.md>) · [View providers →](<03_View_providers.md>) · section 2/8 of [Manage OpenSharing providers for data recipients](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Learn how data recipients can view data provider information and change the provider name in their Azure Databricks user interfaces.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-provider](https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-provider); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To manage providers in your Azure Databricks workspace:

- Your workspace must be enabled for Unity Catalog.
- To view a provider, you must be a metastore admin, or a metastore admin must grant you the `USE PROVIDER` privilege.
- To create a provider, you must be a metastore admin, or a metastore admin must grant you the `CREATE PROVIDER` privilege.
- To update a provider, you must be the owner of the provider object and have the `CREATE PROVIDER` privilege. For details, see [Update a provider (rename, change owner, comment)](#update).

For this reason, if your workspace was created without a metastore admin, a Azure Databricks account admin must grant a user or group the metastore admin role before you can work with provider objects in Azure Databricks. See [Get started with Unity Catalog](<../../27_Unity_Catalog/get_started.md>) and [Metastore admins](<../../27_Unity_Catalog/admin_privileges/04_Metastore_admins.md#metastore-admins>).
