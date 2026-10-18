---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/manage_provider"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-provider"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage OpenSharing providers for data recipients

**Learn page, split into 8 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-provider)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how data recipients can view data provider information and change the provider name in their Azure Databricks user interfaces.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-provider](https://learn.microsoft.com/en-us/azure/databricks/opensharing/manage-provider); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how to use Unity Catalog to get information about data providers who are sharing data with you using OpenSharing. It also describes what a provider object is and when you might need to create a provider object in your Unity Catalog metastore, a task that most recipients should never need to do.

Important

Data recipients must have access to a Databricks workspace that is enabled for [Unity Catalog](<../../27_Unity_Catalog/unity_catalog.md>) to use the functionalities described. This page does not apply to recipients who do not have Unity Catalog-enabled workspaces.

## Sections (read in order)

1. [Do recipients need to create provider objects?](<01_Do_recipients_need_to_create_provi.md>)
2. [Requirements](<02_Requirements.md>)
3. [View providers](<03_View_providers.md>)
4. [View provider details](<04_View_provider_details.md>)
5. [View shares that a provider has shared with you](<05_View_shares_that_a_provider_has_sh.md>)
6. [Update a provider (rename, change owner, comment)](<06_Update_a_provider_rename_change_ow.md>)
7. [Rotate credentials for open recipients](<07_Rotate_credentials_for_open_recipi.md>)
8. [Delete a provider](<08_Delete_a_provider.md>)
