---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/onelake/02_Set_up_catalog_federation"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/onelake"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable OneLake catalog federation - Set up catalog federation

[← Requirements](<01_Requirements.md>) · [Access unstructured data →](<03_Access_unstructured_data.md>) · section 2/3 of [Enable OneLake catalog federation](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to enable OneLake federation to directly access Lakehouse and Warehouse data. Enable Unity Catalog to govern tables stored in OneLake.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/onelake](https://learn.microsoft.com/en-us/azure/databricks/query-federation/onelake); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following steps guide you through creating the connection and foreign catalog for OneLake federation.

### Step 1: Set up Azure authentication

OneLake federation supports two authentication methods.

- Azure Managed Identity (recommended): Uses a Databricks Access Connector with a managed identity.
- Azure Service Principal: Uses a Microsoft Entra ID application with client credentials. This method supports cross-tenant authentication, allowing Databricks to access Fabric workspaces located in a different Azure tenant.

#### Option A: Create an access connector (Managed Identity)

The Databricks Access Connector creates a managed identity that Azure Databricks uses to authenticate with OneLake.

1. In the Azure Portal, search for and create a new **Access Connector for Azure Databricks** resource.
2. Follow the prompts to create the connector. This resource creates a system-assigned Managed Identity.
3. Record the **Resource ID** of the newly created connector. You need this ID when creating the Unity Catalog storage credential.

   The resource ID is in the format:

   ```
   /subscriptions/<subscription-id>/resourceGroups/<resource-group>/providers/Microsoft.Databricks/accessConnectors/<connector-name>
   ```

For more information about creating access connectors and using managed identities, see [Use Azure managed identities in Unity Catalog to access storage](<../azure_managed_identities/_index.md>).

#### Option B: Register a service principal

If you prefer to use a service principal instead of a managed identity:

1. In the Azure Portal, navigate to **Microsoft Entra ID** > **App registrations** and register a new application (or use an existing one).
2. Record the **Application (client) ID** and the **Directory (tenant) ID**.
3. Under **Certificates & secrets**, create a new client secret and record the **secret value**.

### Step 2: Grant permissions in Fabric

Grant the managed identity or service principal permission to read the Fabric data. You can grant a workspace role, which covers every data item in the workspace, or grant permissions on only the data items you want to federate.

#### Option A: Assign a workspace role

1. In the Fabric portal, navigate to the workspace that contains your Lakehouse or Warehouse data items.
2. In the workspace, click the **Workspace settings** gear icon, then click **Manage access**.
3. Click **Add people or groups**.
4. Search for and select the Managed Identity or service principal. For Managed Identity, the name should match the access connector you created earlier. For a service principal, search for the application name you registered.
5. Assign the identity the **Contributor** role at minimum. You can also assign **Member** or **Admin** roles.
6. Click **Add**.
7. Verify that the identity appears in the access list with the appropriate role. Permissions on individual Lakehouse and Warehouse items are inherited from the workspace-level role.

#### Option B: Grant permissions on individual data items

Azure Databricks reads OneLake data through the OneLake APIs, so the identity needs a permission that grants OneLake read access. The SQL-only permission (**Read all with SQL analytics endpoint**) is not sufficient.

Before you assign permissions on individual data items, assign the identity the **Viewer** role at the Fabric workspace level. Follow the steps in Option A, selecting **Viewer** instead of **Contributor**.

1. In the Fabric portal, navigate to the workspace that contains your data items.
2. Next to the data item you want to federate, click the ellipsis (**...**), then click **Manage permissions**.
3. Click **Add user**, then search for and select the Managed Identity or service principal.
4. Select the **Read all** permission that grants OneLake read access. Depending on the item type and your Fabric version, this permission is labeled **Read all with Apache Spark** or **Read all OneLake data**. For more information, see [Item permissions](https://learn.microsoft.com/en-us/fabric/security/permission-model#item-permissions) in the Microsoft Fabric documentation.
5. Click **Grant**.
6. Repeat these steps for each data item you want to federate.

### Step 3: Create a storage credential

Create a storage credential in Unity Catalog that references the identity you configured in Step 1.

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Add or plus icon](<../../_media/add_icon_c563c9_5492be.png>) plus icon and select **Create a credential** from the menu.

If you're using a Managed Identity:

1. In the **Create a new credential** modal, for **Credential Type**, choose **Azure Managed Identity**.
2. For **Credential name**, enter a **Name** for the storage credential (for example, `onelake_storage_cred`).
3. For **Access connector ID**, enter the resource ID of the access connector you created earlier.
4. (Optional) Add a comment.
5. Click **Create**.

If you are using a Service Principal:

You cannot create a service principal storage credential using Catalog Explorer. You must be a Azure Databricks account admin and use the [Storage Credentials API](https://docs.databricks.com/api/workspace/storagecredentials/create). For example:

```bash
curl -X POST -n \
https://<databricks-instance>/api/2.1/unity-catalog/storage-credentials \
-d '{
   "name": "<storage-credential-name>",
   "read_only": true,
   "azure_service_principal": {
      "directory_id": "<directory-id>",
      "application_id": "<application-id>",
      "client_secret": "<client-secret>"
   },
   "skip_validation": "false"
   }'
```

You can also create a storage credential by using [Databricks Terraform provider](<../../23_Developers/terraform/_index.md>) and [databricks\_storage\_credential](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/storage_credential).

### Step 4: Create a Unity Catalog connection

Create a Unity Catalog connection that uses the storage credential to access OneLake.

#### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Add or plus icon](<../../_media/add_icon_c563c9_5492be.png>) plus icon and select **Create a connection** from the menu.
3. On the **Connection basics** page, enter a **Connection name** (for example, `onelake_connection`).
4. Select a **Connection type** of **OneLake**.
5. (Optional) Add a comment.
6. Click **Next**.
7. On the **Connection details** page, for **Credential**, select the storage credential you created in the previous step (for example, `onelake_storage_cred`).
8. For **Workspace**, enter the workspace ID of your Fabric workspace.
9. Click **Create connection**.

#### SQL

Run the following command in a notebook or the Databricks SQL query editor. Replace the placeholder values:

- `<connection-name>`: A name for the connection.
- `<workspace-id>`: The GUID of your OneLake workspace.
- `<storage-credential-name>`: The name of the storage credential you created in step 3.

```sql
CREATE CONNECTION <connection-name> TYPE onelake
OPTIONS (
  workspace '<workspace-id>',
  credential '<storage-credential-name>'
);
```

### Step 5: Create a foreign catalog

A foreign catalog links a specific Fabric data item to a catalog in Unity Catalog.

#### Get the Fabric data item ID

1. In the Fabric portal, navigate to the target Lakehouse or Warehouse.
2. Copy the **Data Item ID**, which is a GUID (for example, `f089354e-8366-4e18-aea3-4cb4a3a50b48`).

   You can find this GUID in the Fabric UI or by copying it from your browser URL when you navigate to the Lakehouse or Warehouse:

   ```
   https://app.fabric.microsoft.com/groups/<workspace-id>/lakehouses/<data-item-id>?experience=power-bi
   ```

#### Create the catalog

##### Catalog Explorer

1. In your Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Add or plus icon](<../../_media/add_icon_c563c9_5492be.png>) plus icon and select **Create a catalog** from the menu.
3. On the **Create a new catalog** dialog, enter a name for the catalog (for example, `fabric_sales`).
4. Select a **Type** of **Foreign**.
5. Select the **Connection** you created in Step 4 (for example, `onelake_connection`).
6. For **Data item**, enter the data item ID you copied from the Fabric portal.
7. For **Item type**, select the type that matches your data item from the dropdown list.
8. (Optional) Click **Test connection** to validate your configuration.
9. Click **Create**.

##### SQL

Run the following SQL command in a notebook or the Databricks SQL query editor. Items in square brackets are optional. Replace the placeholder values:

- `<catalog-name>`: Name for the catalog in Azure Databricks.
- `<connection-name>`: The connection you created in step 4.
- `<data-item-id>`: GUID of the Fabric Lakehouse or Warehouse.
- `<item-type>`: `Lakehouse` or `Warehouse`.

```sql
CREATE FOREIGN CATALOG [IF NOT EXISTS] <catalog-name> USING CONNECTION <connection-name>
OPTIONS (
  data_item '<data-item-id>',
  item_type '<item-type>'
);
```

You can also specify the following optional parameters:

```sql
CREATE FOREIGN CATALOG <catalog-name> USING CONNECTION <connection-name>
OPTIONS (
  data_item '<data-item-id>',
  item_type 'Lakehouse',
  create_volume_for_lakehouse_files 'true'
);
```

- `create_volume_for_lakehouse_files`: `true` (default) or `false`. When `true`, creates a volume for the `/Files` folder of the Lakehouse. Applies only to Lakehouse items. See [Access unstructured data](#access-unstructured-data).

The catalog syncs automatically, making the Fabric tables available immediately.
