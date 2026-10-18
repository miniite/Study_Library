---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/read_data_open_databricks/02_Import_a_provider_and_query_shared"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-open-databricks"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Import a provider and read shared data in Azure Databricks - Import a provider and query shared data

[← Requirements](<01_Requirements.md>) · [Limitations →](<03_Limitations.md>) · section 2/3 of [Import a provider and read shared data in Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Import an open provider into Databricks and read its shared tables in Catalog Explorer or a Python notebook.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-open-databricks](https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-open-databricks); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section describes how to import a provider and how to query the shared data in Catalog Explorer or in a Python notebook:

- If your Azure Databricks workspace is enabled for Unity Catalog, use the Import provider UI in Catalog Explorer. You can do the following without needing to store or specify a credential file:

  - Create catalogs from shares with the click of a button.
  - Use Unity Catalog access controls to grant access to shared tables.
  - Query shared data using standard Unity Catalog syntax.
  - Apply a rotated credential to the existing provider object without recreating the catalog. See [Rotate credentials for open recipients](<../manage_provider/_index.md>).
- If your Azure Databricks workspace is not enabled for Unity Catalog, follow the Python notebook instructions instead.

### Catalog Explorer

**Permissions required**: A metastore admin or a user with the `CREATE PROVIDER` privilege for your Unity Catalog metastore. To create catalogs from the share, you need the `CREATE CATALOG` privilege.

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog** to open Catalog Explorer.
2. At the top of the **Catalog** pane, click ![Gear icon.](<../../_media/gearicon_a97e6e_71c917.svg>) and select **OpenSharing**. Alternatively, in the upper-right corner, click **Share > OpenSharing**.
3. On the **Shared with me** tab, click **Install share**.
4. Enter the provider name. The name cannot include spaces.
5. Upload the credential file that the provider shared with you. Many providers have their own OpenSharing networks that you can receive shares from. For more information, see [Provider-specific configurations](<../share_data_open.md#proprietary>).
6. (Optional) Enter a comment.

   ![Import a provider's credential file directly from a provider](<../../_media/import_provider_new2_e086b3_bbda43.png>)
7. Click **Import**.
8. On the **Shares** tab, click **Create catalog** on the share row to create catalogs from shared data.

   For information about using SQL or the Databricks CLI to create a catalog from a share, see [Create a catalog from a share](<../read_data_databricks/_index.md>).
9. Grant access to the catalogs. See [How do I make shared data available to my team?](<../read_data_databricks/_index.md>) and [Manage permissions for the schemas, tables, and volumes in an OpenSharing catalog](<../read_data_databricks/_index.md>).
10. Read the shared data objects just like you would any data object that is registered in Unity Catalog.

    For details and examples, see [Access data in a shared table or volume](<../read_data_databricks/_index.md>).

### Python

Read shared data using a notebook in your Azure Databricks workspace if your workspace is not enabled for Unity Catalog. Store the credential file in Azure Databricks, then use it to authenticate to the data provider and read the shared data.

Note

These instructions assume that your Azure Databricks workspace is not enabled for Unity Catalog. If you are using Unity Catalog, you do not need to point to the credential file when you read from the share. You can read from shared tables just like you do from any table registered in Unity Catalog. Databricks recommends that you use the Import provider UI in Catalog Explorer instead of the instructions provided here.

First store the credential file as a Azure Databricks workspace file so that users on your team can access shared data.

1. To import the credential file in your Azure Databricks workspace, see [Import a file](<../../06_Data_guides/workspace_basics.md#import-file>).
2. You can grant other users permission to access the file by clicking ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) next to the file, then **Share (Permissions)**. Input the Azure Databricks identities that should have access to the file. For more information on file permissions, see [File ACLs](<../../26_Security_compliance/access_control/_index.md>).

Now that the credential file is stored, create a notebook to list and read shared tables.

1. In your Azure Databricks workspace, click **New > Notebook**. For more information on Azure Databricks notebooks, see [Databricks notebooks](<../../20_Notebooks/notebooks.md>).
2. Install the `delta-sharing` connector and use Python, `pandas`, or Apache Spark to list and read the shared tables. Use the workspace path to your credential file (for example, `/Workspace/Users/user.name@email.com/config.share`) as the profile path. For code examples, see [Pandas: Read shared data](<../read_data_open/_index.md>) and [Apache Spark: Read shared data](<../read_data_open/01_Prerequisites_Iceberg_clients_Read.md#apache-spark>).
3. In addition to the Python and Apache Spark commands, you can query shared data using SQL. Create a local table in the workspace from the shared table, then query the local table. The shared data is not stored or cached in the local table. Each time you query the local table, you see the current state of the shared data.

   Replace the variables as follows:

   - `<local-table-name>`: the name of the local table.
   - `<profile-path>`: the location of the credential file.
   - `<share-name>`: the value of `share=` for the table.
   - `<schema-name>`: the value of `schema=` for the table.
   - `<table-name>`: the value of `name=` for the table.

   ```
   %sql
   DROP TABLE IF EXISTS <local-table-name>;

   CREATE TABLE <local-table-name> USING deltaSharing LOCATION "<profile-path>#<share-name>.<schema-name>.<table-name>";

   SELECT * FROM <local-table-name> LIMIT 10;
   ```
4. When you run the command, the shared data is queried directly. As a test, the table is queried and the first 10 results are returned.
5. If the output is empty or doesn't contain the data you expect, contact the data provider.

OpenSharing Python connector limitations apply. See  [OpenSharing Python connector limitations](<../read_data_open/_index.md>).
