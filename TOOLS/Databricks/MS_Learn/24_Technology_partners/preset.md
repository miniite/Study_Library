---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/preset"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/partners/bi/preset"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to Preset

**Learn page** · `integration` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/preset)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to set up Azure Databricks to integrate with Preset.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/partners/bi/preset](https://learn.microsoft.com/en-us/azure/databricks/partners/bi/preset); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Preset provides modern business intelligence for your entire organization. Preset provides a powerful, easy to use data exploration and visualization platform, powered by open source Apache Superset.

You can integrate your Databricks SQL warehouses (formerly Databricks SQL endpoints) and Azure Databricks clusters with Preset.

## Connect to Preset using Partner Connect

To connect your Azure Databricks workspace to Preset using Partner Connect, see [Connect to BI partners using Partner Connect](<bi.md>).

Note

Partner Connect only supports Databricks SQL warehouses for Preset. To connect a cluster in your Azure Databricks workspace to Preset, connect to Preset manually.

## Connect to Preset manually

In this section, you connect an existing SQL warehouse or cluster in your Azure Databricks workspace to Preset.

Note

For SQL warehouses, you can use Partner Connect to simplify the connection process.

### Requirements

Before you integrate with Preset manually, you must have the following:

- A cluster or SQL warehouse in your Azure Databricks workspace.

  - [Compute configuration reference](<../18_Compute/configure/_index.md>).
  - [Create a SQL warehouse](<../18_Compute/create/_index.md>).
- The connection details for your cluster or SQL warehouse, specifically the **Server Hostname**, **Port**, and **HTTP Path** values.

  - [Get connection details for an Azure Databricks compute resource](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details).
- An Azure Databricks [personal access token](<../23_Developers/pat/_index.md>) or a [Microsoft Entra ID (formerly Azure Active Directory) token](<../23_Developers/auth.md>).. To create a personal access token, follow the steps in [Create personal access tokens for workspace users](<../23_Developers/pat/_index.md>).

  Note

  As a security best practice, when you authenticate with automated tools, systems, scripts, and apps, Databricks recommends that you use personal access tokens belonging to [service principals](<../25_Administration/service_principals.md>) instead of workspace users. To create tokens for service principals, see [Manage tokens for a service principal](<../25_Administration/manage_service_principals/_index.md>).

### Steps to connect

To connect to Preset manually, do the following:

1. [Create a new Preset account](https://manage.app.preset.io/starter-registration/), or [sign in to your existing Preset account](https://manage.app.preset.io/login/).
2. Click **+ Workspace**.
3. In the **Add New Workspace** dialog, enter a name for the workspace, select the workspace region that is nearest to you, and then click **Save**.
4. Open the workspace by clicking the workspace tile.
5. On the toolbar, click **Catalog** > **Databases**.
6. Click **+ Database**.
7. In the **Connect a database** dialog, in the **Supported Databases** list, select one of the following:

   - For a SQL warehouse, select **Databricks SQL Warehouse**.
   - For a cluster, select **Databricks Interactive Cluster**.
8. For **SQLAlchemy URI**, enter the following value:

   For a SQL warehouse:

   ```
   databricks+pyodbc://token:{access token}@{server hostname}:{port}/{database name}
   ```

   For a cluster:

   ```
   databricks+pyhive://token:{access token}@{server hostname}:{port}/{database name}
   ```

   Replace:

   - `{access token}` with the Azure Databricks personal access token value<!– or Azure Active Directory token value –> from the [requirements](#requirements).
   - `{server hostname}` with the **Server Hostname** value from the requirements.
   - `{port}` with the **Port** value from the requirements.
   - `{database name}` with the name of the target database in your Azure Databricks workspace.

   For example, for a SQL warehouse:

   ```
   databricks+pyodbc://token:dapi...@adb-1234567890123456.7.azuredatabricks.net:443/default
   ```

   For example, for a cluster:

   ```
   databricks+pyhive://token:dapi...@adb-1234567890123456.7.azuredatabricks.net:443/default
   ```
9. Click the **Advanced** tab, and expand **Other**.
10. For **Engine Parameters**, enter the following value:

    For a SQL warehouse:

    ```
    {"connect_args": {"http_path": "sql/1.0/warehouses/****", "driver_path": "/opt/simba/spark/lib/64/libsparkodbc_sb64.so"}}
    ```

    For a cluster:

    ```
    {"connect_args": {"http_path": "sql/protocolv1/o/****"}}
    ```

    Replace `sql/protocolv1/o/****` with the **HTTP Path** value from the [requirements](#requirements).

    For example, for a SQL warehouse:

    ```
    {"connect_args": {"http_path": "sql/1.0/warehouses/ab12345cd678e901", "driver_path": "/opt/simba/spark/lib/64/libsparkodbc_sb64.so"}}
    ```

    For example, for a cluster:

    ```
    {"connect_args": {"http_path": "sql/protocolv1/o/1234567890123456/1234-567890-buyer123"}}
    ```
11. Click the **Basic** tab, and then click **Test Connection**.

    Note

    For connection troubleshooting, see [Database Connection Walkthrough for Databricks](https://docs.preset.io/v1/docs/databricks) on the Preset website.
12. After the connection succeeds, click **Connect**.

## Additional resources

Explore one or more of the following resources on the [Preset website](https://preset.io/):

- [Introducing Preset Cloud](https://preset.io/product/)
- [Preset documentation](https://docs.preset.io/)
- [Connect Data to Preset](https://docs.preset.io/docs/connect-data-to-preset)
- [Getting Started Guide](https://docs.preset.io/docs/welcome-to-preset)
- [Sharing and Collaborating](https://docs.preset.io/docs/how-to-share)
- [Support](https://preset.io/support/)
