---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/azure_managed_identities"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/azure-managed-identities"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Azure managed identities in Unity Catalog to access storage

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/azure-managed-identities)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use Azure managed identities to connect to Azure Databricks Unity Catalog metastore root storage and other external storage accounts.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/azure-managed-identities](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/azure-managed-identities); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how to use Azure managed identities for connecting to storage containers on behalf of Unity Catalog users.

## Sections (read in order)

1. [What are Azure managed identities?](<01_What_are_Azure_managed_identities.md>)
2. [Configure a managed identity for Unity Catalog](<02_Configure_a_managed_identity_for_U.md>)
3. [Use a managed identity to access the Unity Catalog root storage account](<03_Use_a_managed_identity_to_access_t.md>)
4. [Use a managed identity to access external storage managed in Unity Catalog](<04_Use_a_managed_identity_to_access_e.md>)
5. [(Recommended for VNet-injected workspaces) Configure trusted access to Azure Storage based on your managed identity](<05_Recommended_for_VNet_injected_work.md>)
6. [Upgrade your existing Unity Catalog metastore to use a managed identity to access its root storage](<06_Upgrade_your_existing_Unity_Catalo.md>)
