---
id: "TOOLS/Databricks/MS_Learn/25_Administration/data_access_configuration"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/sql/data-access-configuration"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Data access configurations

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/sql/data-access-configuration)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how workspace admins configure access to external data objects for SQL warehouses.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/sql/data-access-configuration](https://learn.microsoft.com/en-us/azure/databricks/admin/sql/data-access-configuration); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

These instructions apply to legacy data access patterns. Databricks recommends using Unity Catalog external locations for data access. See [Connect to cloud object storage using Unity Catalog](<../06_Data_guides/cloud_storage/_index.md>).

This article describes how to manage data access properties for SQL warehouses in a workspace.

Important

Changing these settings restarts all running SQL warehouses.

## Configure a service principal

To configure access for your SQL warehouses to an Azure Data Lake Storage storage account using service principals, follow these steps:

1. Register a [Microsoft Entra ID (formerly Azure Active Directory) application](https://learn.microsoft.com/en-us/azure/databricks/connect/storage/azure-storage) and record the following properties:

   - **Application (client) ID**: An ID that uniquely identifies the Microsoft Entra ID application.
   - **Directory (tenant) ID**: An ID that uniquely identifies the Microsoft Entra ID instance (called directory (tenant) ID in Azure Databricks).
   - **Client secret**: The value of a client secret created for this application registration. The application will use this secret string to prove its identity.
2. On your storage account, add a role assignment for the application registered at the previous step to give it access to the storage account.
3. Create an Azure Key Vault-backed or Databricks-scoped secret scope, see [Manage secret scopes](<../26_Security_compliance/secrets/_index.md>), and record the value of the scope name property:

   - **Scope name**: The name of the created secret scope.
4. If using Azure Key Vault, create a secret in Azure Key Vault, using the **Client secret** in the **Value** field. Keep a record of the secret name that you chose.

   - **Secret name**: The name of the created Azure Key Vault secret.
5. If using a Databricks-backed scope, [create a new secret](<../26_Security_compliance/secrets/_index.md>) using the Databricks CLI and use it to store the client secret that you have obtained in Step 1. Keep a record of the secret key that you entered at this step.

   - Secret key: The key of the created Databricks-backed secret.

   Note

   Optionally, you can create an additional secret to store the client ID obtained at Step 1.
6. Click your username in the top bar of the workspace and select **Settings** from the drop-down.
7. Click the **Compute** tab.
8. Click **Manage** next to **SQL warehouses**.
9. In the Data Access Configuration field, click the **Add Service Principal** button.
10. Configure the properties for your Azure Data Lake Storage storage account.
11. Click **Add**.

    ![ADLS2 storage account](<../_media/storage_account_035869_8f6b73.png>)

    You will see that new entries have been added to the Data Access Configuration textbox.
12. Click **Save**.

You can also edit the Data Access Configuration textbox entries directly.

## Configure data access properties for SQL warehouses

To configure all warehouses with data access properties:

1. Click your username in the top bar of the workspace and select **Settings** from the drop-down.
2. Click the **Compute** tab.
3. Click **Manage** next to **SQL warehouses**.
4. In the **Data Access Configuration** textbox, specify key-value pairs containing [metastore properties](#supported-properties).

   Important

   To set a Spark configuration property to the value of a secret without exposing the secret value to Spark, set the value to `{{secrets/<secret-scope>/<secret-name>}}`. Replace `<secret-scope>` with the secret scope and `<secret-name>` with the secret name. The value must start with `{{secrets/` and end with `}}`. For more information about this syntax, see [Manage secrets](<../26_Security_compliance/secrets/_index.md>).
5. Click **Save**.

You can also configure data access properties using the [Databricks Terraform provider](<../23_Developers/terraform/_index.md>) and [databricks\_sql\_global\_config](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/sql_global_config).

### Supported properties

- For an entry that ends with `*`, all properties within that prefix are supported.

  For example, `spark.sql.hive.metastore.*` indicates that both `spark.sql.hive.metastore.jars` and `spark.sql.hive.metastore.version` are supported, and any other properties that start with `spark.sql.hive.metastore`.
- For properties whose values contain sensitive information, you can store the sensitive information in a [secret](<../26_Security_compliance/secrets/_index.md>) and set the property's value to the secret name using the following syntax: `secrets/<secret-scope>/<secret-name>`.

The following properties are supported for SQL warehouses:

- `spark.sql.hive.metastore.*`
- `spark.sql.warehouse.dir`
- `spark.hadoop.datanucleus.*`
- `spark.hadoop.fs.*`
- `spark.hadoop.hive.*`
- `spark.hadoop.javax.jdo.option.*`
- `spark.hive.*`

For more information about how to set these properties, see [External Hive metastore](https://learn.microsoft.com/en-us/azure/databricks/archive/external-metastores/external-hive-metastore).
