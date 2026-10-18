---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/manage_storage_credentials"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-storage-credentials"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage storage credentials

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-storage-credentials)

<!-- explainer:start -->
> **From Microsoft Learn** - This article describes administrative tasks for Unity Catalog storage credentials on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-storage-credentials](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/manage-storage-credentials); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how to list, view, update, grant permissions on, and delete [storage credentials](<../cloud_storage/_index.md>).

Databricks recommends that you grant only `CREATE EXTERNAL LOCATION` and no other privileges on storage credentials.

This page describes how to manage storage credentials using Catalog Explorer and SQL commands. For information about using the Databricks CLI or Terraform instead, see the [Databricks Terraform documentation](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/external_location) and [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/).

## Sections (read in order)

1. [List storage credentials](<01_List_storage_credentials.md>)
2. [Assign a storage credential to specific workspaces](<02_Assign_a_storage_credential_to_spe.md>)
3. [Show grants on a storage credential](<03_Show_grants_on_a_storage_credentia.md>)
4. [Grant permissions to create external locations](<04_Grant_permissions_to_create_extern.md>)
5. [Change the owner of a storage credential](<05_Change_the_owner_of_a_storage_cred.md>)
6. [Delete a storage credential](<06_Delete_a_storage_credential.md>)
