---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/azure_managed_identities/02_Configure_a_managed_identity_for_U"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/azure-managed-identities"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Azure managed identities in Unity Catalog to access storage - Configure a managed identity for Unity Catalog

[← What are Azure managed identities?](<01_What_are_Azure_managed_identities.md>) · [Use a managed identity to access the Unity Catalog root storage account →](<03_Use_a_managed_identity_to_access_t.md>) · section 2/6 of [Use Azure managed identities in Unity Catalog to access storage](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn how to use Azure managed identities to connect to Azure Databricks Unity Catalog metastore root storage and other external storage accounts.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/azure-managed-identities](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/azure-managed-identities); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To configure a managed identity to use with Unity Catalog, you first create an access connector for Azure Databricks in Azure. By default, the access connector will deploy with a system-assigned managed identity. You can choose instead to attach a user-assigned managed identity. You then grant the managed identity access to your Azure Data Lake Storage account and use the access connector when you create a Unity Catalog metastore or storage credential.

### Requirements

The Azure user or service principal who creates the access connector must:

- Be a `Contributor` or `Owner` of an Azure resource group.

The Azure user or service principal who grants the managed identity to the storage account must:

- Be an `Owner` or a user with the `User Access Administrator` Azure RBAC role on the storage account.

### Step 1: Create an access connector for Azure Databricks

The Access Connector for Azure Databricks is a first-party Azure resource that lets you connect managed identities to an Azure Databricks account. Each access connector for Azure Databricks can include a system-assigned managed identity, one or more user-assigned managed identities, or both.

1. Log in to the Azure Portal as a Contributor or Owner of a resource group.
2. Click **+ Create** or **Create a new resource**.
3. Search for **Access Connector for Azure Databricks** and select it.
4. Click **Create**.
5. On the **Basics** tab, accept, select, or enter values for the following fields:

   - **Subscription**: This is the Azure subscription that the access connector will be created in. The default is the Azure subscription you are currently using. It can be any subscription in the tenant.
   - **Resource group**: This is the Azure resource group that the access connector will be created in.
   - **Name**: Enter a name that indicates the purpose of the connector.
   - **Region**: This should be the same region as the storage account that you will connect to.
6. Click **Next**, enter tags, and click **Next**.
7. On the **Managed Identity** tab, create the managed identities as follows:

   - To use a system-assigned managed identity, set **Status** to **On**
   - To add user-assigned managed identities, click **+ Add** and select one or more user-assigned managed identities.

   ![Configure managed identities for an access connector.](<../../_media/access_connector_managed_id_bc6990_3998bb.png>)
8. Click **Review + create**.
9. When you see the **Validation Passed** message, click **Create**.
10. When the deployment is complete, click **Go to resource**.
11. Make a note of the **Resource ID**.

    The resource ID is in the format:

    ```
    /subscriptions/12f34567-8ace-9c10-111c-aea8eba12345/resourceGroups/<resource-group>/providers/Microsoft.Databricks/accessConnectors/<connector-name>
    ```

### Step 2: Grant the managed identity access to the storage account

To grant the permissions in this step, you must have the `Owner` or `User Access Administrator` Azure RBAC role on your storage account.

You have the following options when you grant the managed identity access to the storage account and container:

- Grant read and write access to the entire storage account using the `Storage Blob Data Contributor` role.
- Grant a more limited role on the storage account using the `Storage Blob Delegator` role and read and write access to a specific container using the `Storage Blob Data Contributor` role.

The instructions that follow assume that you are granting the `Storage Blob Data Contributor` role on the storage account, but you can substitute the other options as needed:

1. Log in to your Azure Data Lake Storage account.
2. Go to **Access Control (IAM)**, click **+ Add**, and select **Add role assignment**.
3. Select the **Storage Blob Data Contributor** role and click **Next**.
4. Under **Assign access to**, select **Managed identity**.
5. Click **+Select Members**, and select either **Access connector for Azure Databricks** or **User-assigned managed identity**.
6. Search for your connector name or user-assigned identity, select it, and click **Review and Assign**.

### Step 3: Grant the managed identity access to file events

File events permissions allow Databricks to set up and manage notification infrastructure that routes file change metadata from your ADLS storage account to Databricks using Azure Storage Queues and Event Grid. They do not grant any new access to your data; file contents are never transmitted through this infrastructure.

- **Storage Queue Data Contributor**: Allows Databricks to subscribe to file change event notifications from an Azure storage queue.
- **Storage Account Contributor**: Allows Databricks to automatically create the Azure storage queue and configure event routing. Without this role, you must create the storage queue and configure the event subscription manually.
- **EventGrid Data Contributor**: Allows Databricks to automatically configure Event Grid subscriptions that route file change events to the storage queue. Without this role, you must configure the event subscription manually.

To assign these roles and enable file events for external locations, see  [Set up file events for an external location](<../manage_external_locations/_index.md>).
