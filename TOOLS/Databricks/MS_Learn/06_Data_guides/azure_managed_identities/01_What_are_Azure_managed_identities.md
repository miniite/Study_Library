---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/azure_managed_identities/01_What_are_Azure_managed_identities"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/azure-managed-identities"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Azure managed identities in Unity Catalog to access storage - What are Azure managed identities?

[← overview](<_index.md>) · [Configure a managed identity for Unity Catalog →](<02_Configure_a_managed_identity_for_U.md>) · section 1/6 of [Use Azure managed identities in Unity Catalog to access storage](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn how to use Azure managed identities to connect to Azure Databricks Unity Catalog metastore root storage and other external storage accounts.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/azure-managed-identities](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/azure-managed-identities); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Unity Catalog](<../../27_Unity_Catalog/unity_catalog.md>) can be configured to use an [Azure managed identity](https://learn.microsoft.com/en-us/azure/active-directory/managed-identities-azure-resources/overview) to access storage containers on behalf of Unity Catalog users. Managed identities provide an identity for applications to use when they connect to resources that support Microsoft Entra ID authentication.

You can use managed identities in Unity Catalog to support two primary use cases:

- As an identity to connect to the metastore's managed storage accounts (where managed tables are stored).
- As an identity to connect to other external storage accounts (either for file-based access or for accessing existing datasets through external tables).

Configuring Unity Catalog with a managed identity has the following benefits over configuring Unity Catalog with a service principal:

- Managed identities do not require you to maintain credentials or rotate secrets.
- If your Azure Databricks workspace is deployed in your own VNet (also known as VNet injection) and you use a storage firewall to protect an Azure Data Lake Storage account, you can use the managed identity to connect the workspace to that account. See [(Recommended for VNet-injected workspaces) Configure trusted access to Azure Storage based on your managed identity](#trusted-access).
