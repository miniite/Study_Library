---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/azure_managed_identities/03_Use_a_managed_identity_to_access_t"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/azure-managed-identities"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Azure managed identities in Unity Catalog to access storage - Use a managed identity to access the Unity Catalog root storage account

[← Configure a managed identity for Unity Catalog](<02_Configure_a_managed_identity_for_U.md>) · [Use a managed identity to access external storage managed in Unity Catalog →](<04_Use_a_managed_identity_to_access_e.md>) · section 3/6 of [Use Azure managed identities in Unity Catalog to access storage](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn how to use Azure managed identities to connect to Azure Databricks Unity Catalog metastore root storage and other external storage accounts.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/azure-managed-identities](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/azure-managed-identities); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section describes how to give the managed identity access to the root storage account when you create a Unity Catalog metastore.

To learn how to upgrade an existing Unity Catalog metastore to use a managed identity, see [Upgrade your existing Unity Catalog metastore to use a managed identity to access its root storage](#upgrade-metastore).

1. As an Azure Databricks account admin, log in to the [Azure Databricks account console](https://accounts.azuredatabricks.net/login/).
2. Click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
3. Click **Create Metastore**.
4. Enter values for the following fields:

   - **Name** for the metastore.
   - **Region** where the metastore will be deployed.

     For best performance, co-locate the access connector, workspaces, metastore and cloud storage location in the same cloud region.
   - **ADLS Gen 2 path**: enter the path to the storage container that you will use as root storage for the metastore.

     Ensure that the path starts with `abfss://`.
   - **Access Connector ID**: enter the Azure Databricks access connector's resource ID in the format:

     ```
     /subscriptions/12f34567-8ace-9c10-111c-aea8eba12345/resourceGroups/<resource-group>/providers/Microsoft.Databricks/accessConnectors/<connector-name>
     ```
   - (Optional) **Managed Identity ID**: If you created the access connector using a user-assigned managed identity, enter the resource ID of the managed identity.
5. Click **Create**.
6. When prompted, select workspaces to link to the metastore.
