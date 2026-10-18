---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/create_metastore/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/create-metastore"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a Unity Catalog metastore - Requirements

[← overview](<_index.md>) · [Step 1 (Optional): Create a storage container for metastore-level managed storage →](<02_Step_1_Optional_Create_a_storage_c.md>) · section 1/4 of [Create a Unity Catalog metastore](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to create a Unity Catalog metastore for your Azure Databricks account and link it to workspaces.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/create-metastore](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/create-metastore); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before you begin, you should familiarize yourself with the basic Unity Catalog concepts, including metastores and managed storage. See [What is Unity Catalog?](<../unity_catalog.md>).

You should also confirm that you meet the following requirements for all setup steps:

- You must be an Azure Databricks account admin.

  The first Azure Databricks account admin must be a Microsoft Entra ID Global Administrator at the time that they first log in to the Azure Databricks account console. Upon first login, that user becomes an Azure Databricks account admin and no longer needs the Microsoft Entra ID Global Administrator role to access the Azure Databricks account. The first account admin can assign users in the Microsoft Entra ID tenant as additional account admins (who can themselves assign more account admins). Additional account admins do not require specific roles in Microsoft Entra ID.
- The workspaces that you attach to the metastore must be on the Azure Databricks [Premium plan](https://databricks.com/product/pricing/platform-addons).
- If you want to set up metastore-level root storage, you must have permission to create the following in your Azure tenant:

  - A storage account to use with Azure Data Lake Storage. See [Create a storage account to use with Azure Data Lake Storage](https://learn.microsoft.com/en-us/azure/storage/blobs/create-data-lake-storage-account).
  - A new resource to hold a system-assigned managed identity. This requires that you be a Contributor or Owner of a resource group in any subscription in the tenant.
