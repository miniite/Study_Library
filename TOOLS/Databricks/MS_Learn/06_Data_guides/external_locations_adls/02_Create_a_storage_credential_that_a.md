---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/external_locations_adls/02_Create_a_storage_credential_that_a"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/external-locations-adls"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to an Azure Data Lake Storage Gen2 (ADLS Gen2) external location - Create a storage credential that accesses ADLS Gen2

[← Requirements](<01_Requirements.md>) · [Create an external location for an ADLS Gen2 container →](<03_Create_an_external_location_for_an.md>) · section 2/4 of [Connect to an Azure Data Lake Storage Gen2 (ADLS Gen2) external location](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to use Unity Catalog to connect to an Azure Data Lake Storage Gen2 external location from Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/external-locations-adls](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/external-locations-adls); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To create a storage credential for access to an ADLS Gen2 container, you first create an access connector for Azure Databricks with a managed identity, then grant the managed identity access to your storage account.

### Step 1: Create an access connector for Azure Databricks

An access connector for Azure Databricks is a first-party Azure resource that lets you connect managed identities to an Azure Databricks account. Each access connector for Azure Databricks can include a system-assigned managed identity, one or more user-assigned managed identities, or both.

1. Log in to the Azure Portal as a Contributor or Owner of a resource group.
2. Click **+ Create** or **Create a resource**.
3. Search for **Access Connector for Azure Databricks** and select it.
4. Click **Create**.
5. On the **Basics** tab, accept, select, or enter values for the following fields:

   - **Subscription**: This is the Azure subscription that the access connector will be created in. The default is the Azure subscription you are currently using. It can be any subscription in the tenant.
   - **Resource group**: This is the Azure resource group that the access connector will be created in.
   - **Name**: Enter a name that indicates the purpose of the connector.
   - **Region**: This should be the same region as the storage account that you will connect to.
6. Click **Next**, enter tags, and click **Next**.
7. On the **Managed Identity** tab, create the managed identities as follows:

   - To use a system-assigned managed identity, set **Status** to **On**.
   - To add user-assigned managed identities, click **+ Add** and select one or more user-assigned managed identities.

   ![Configure managed identities for an access connector.](<../../_media/access_connector_managed_id_bc6990_3998bb.png>)
8. Click **Review + create**.
9. Review your configuration settings, then click **Create**.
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

Granting your managed identity access to file events allows Azure Databricks to subscribe to file event notifications emitted by cloud providers. This makes file processing more efficient. For more information, see  [Set up file events for an external location](<../manage_external_locations/_index.md>).

To grant the permissions in this step, you must have the Owner or User Access Administrator Azure RBAC role on your storage account.

1. Log in to your Azure Data Lake Storage account.
2. Go to **Access Control (IAM)**, click **+ Add**, and select **Add role assignment**.
3. Select the **Storage Queue Data Contributor** role, and click **Next**.
4. Under **Assign access to**, select **Managed identity**.
5. Click **+Select Members**, and select either **Access connector for Azure Databricks** or **User-assigned managed identity**.
6. Search for your connector name or user-assigned identity, select it, and click **Review and Assign**.

### Step 4: Grant Azure Databricks access to configure file events on your behalf

Note

If you do not grant Azure Databricks access to configure file events on your behalf, you must configure file events manually for each location. Skipping this manual configuration limits your access to several Databricks features. For more information about file events, see  [Set up file events for an external location](<../manage_external_locations/_index.md>).

This step allows Azure Databricks to set up file events automatically. To grant the permissions in this step, you must have the Owner or User Access Administrator Azure RBAC roles on your managed identity and the resource group that your Azure Data Lake Storage account is in.

1. Follow the instructions in [Step 3: Grant the managed identity access to file events](#grant-files) and assign the **Storage Account Contributor** to your managed identity.

   This role does not replace the roles granted in steps 2 or 3 on this page, but is in addition to them.
2. Navigate to the Azure resource group that your Azure Data Lake Storage account is in.
3. Go to **Access Control (IAM)**, click **+ Add**, and select **Add role assignment**.
4. Select the **EventGrid EventSubscription Contributor** role and click **Next**.
5. Under **Assign access to**, select **Managed identity**.
6. Click **+Select Members**, and select either **Access connector for Azure Databricks** or **User-assigned managed identity**.
7. Search for your connector name or user-assigned identity, select it, and click **Review and Assign**.

### Step 5: Create the storage credential in Databricks

Now that you have created an access connector with a managed identity and granted it permissions to your storage account, you can create the storage credential in Azure Databricks.

1. Log in to your Unity Catalog-enabled Azure Databricks workspace as a user who has the `CREATE STORAGE CREDENTIAL` privilege on the metastore.
2. In the sidebar, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
3. Click ![Add or plus icon](<../../_media/add_icon_c563c9_5492be.png>), then click **Create a credential**.
4. Select a **Credential Type** of **Azure Managed Identity**.
5. Enter a **Storage credential name** and an optional comment.
6. Enter the **Access Connector ID** (the resource ID you noted in [Step 1](#create-connector)).

   The resource ID is in the format:

   ```
   /subscriptions/12f34567-8ace-9c10-111c-aea8eba12345/resourceGroups/<resource-group>/providers/Microsoft.Databricks/accessConnectors/<connector-name>
   ```
7. (Optional) If you created the access connector using a user-assigned managed identity, enter the **Managed Identity ID** (the resource ID of the managed identity).
8. (Optional) If you want users to have read-only access to the external locations that use this storage credential, click **Advanced Options** and select **Limit to read-only use**. For more information, see [Mark a storage credential as read-only](<../manage_storage_credentials/_index.md>).
9. Click **Create**.
10. (Optional) Bind the storage credential to specific workspaces.

    By default, any privileged user can use the storage credential on any workspace attached to the metastore. If you want to allow access only from specific workspaces, go to the **Workspaces** tab and assign workspaces. See [Assign a storage credential to specific workspaces](<../manage_storage_credentials/_index.md>).

You can now [create an external location](#external-location) that references your storage credential.
