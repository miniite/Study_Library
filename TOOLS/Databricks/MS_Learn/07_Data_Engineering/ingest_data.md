---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/ingest_data"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/ingest-data"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Ingest data into Lakeflow Designer

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/designer/ingest-data)

<!-- explainer:start -->
> **From Microsoft Learn** - Bring data into Lakeflow Designer: browse Unity Catalog tables, drag in local or workspace files, or connect Google Drive, SharePoint, and external databases.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/ingest-data](https://learn.microsoft.com/en-us/azure/databricks/designer/ingest-data); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can bring any data accessible through Azure Databricks into a visual data prep in Lakeflow Designer.

All data ingestion in Designer starts with the **Source** operator. When you open a Source operator's configuration pane, you have the following options.

## Browse existing tables

Click **Browse existing** to open the asset selector and browse tables and volumes in Unity Catalog. Use this option when your data is already in Azure Databricks.

You can also select a Unity Catalog metric view as a source. When you select a metric view, select the dimensions and measures to include, and Designer generates the aggregated query.

## Create an external database connection

In an unconfigured **Source** operator, select **Create external database connection** to connect to an external database. Designer creates a Unity Catalog connection and a [foreign catalog](<../06_Data_guides/database_federation/_index.md>), then opens the catalog so you can select a table.

Creating a new Unity Catalog connection requires the [`CREATE CONNECTION`](<../27_Unity_Catalog/privileges_reference/_index.md>) and [`CREATE CATALOG`](<../27_Unity_Catalog/privileges_reference/_index.md>) privileges on the Unity Catalog metastore.

Designer supports the following connection types:

- Amazon Redshift
- Azure Synapse
- Databricks
- Google BigQuery
- MySQL
- Oracle
- PostgreSQL
- Salesforce Data Cloud
- Salesforce Data Cloud File Sharing
- Snowflake
- SQL Server
- Teradata

If a data source is not available directly in Designer, check [Lakeflow Connect](https://learn.microsoft.com/en-us/azure/databricks/ingestion/overview) for a managed connector. Lakeflow Connect supports ingestion from SaaS applications (Salesforce, Workday, HubSpot, and more), databases, cloud storage, and streaming sources. After you ingest data with Lakeflow Connect into a Unity Catalog table, you can use it as a Source in Designer.

## Ingest a folder or volume

Instead of an individual file, the Source operator can target an entire Unity Catalog volume or folder path. Designer detects the format from the files in the folder and loads them into a single table:

- For structured file formats such as CSV, JSON, Excel, and Parquet, Designer reads all of the files and combines their rows into one table.
- For document files such as PDFs, Designer reads each file as a single row, so you get one row per file.

## Drag and drop a file

Drag a file onto the canvas from the workspace file browser or from your local device to automatically create a **Source** operator. For local files, Designer uploads a copy to a Unity Catalog volume for the operator to read.

Note

Drag and drop of Excel files requires Excel File Format Support to be enabled. See [Read and stream Excel files](<../06_Data_guides/excel.md>).

## Create a table from a file

Select **Create table from file** in the Source configuration pane to upload a local CSV or Excel file and create a Unity Catalog table from it. Use this option when you want the data persisted as a managed table rather than stored in a volume. Additionally, for large amounts of data, this provides the best performance. Uploaded files are subject to the Unity Catalog volume file size limit. See [Work with files in Unity Catalog volumes](<../06_Data_guides/volume_files/_index.md>).

## Import from Google Drive

To import a file from Google Drive:

1. In the Source configuration pane, select **Import from Google Drive**.
2. Select an existing Unity Catalog connection that has access to Google Drive, or select **Create connection** to create one.
3. Provide the file URL.

For connection requirements and setup instructions, see [Ingest files from Google Drive](https://learn.microsoft.com/en-us/azure/databricks/ingestion/google-drive).

## Import from SharePoint

To import a file from SharePoint:

1. In the Source configuration pane, select **Import from SharePoint**.
2. Select an existing Unity Catalog connection that has access to your SharePoint site, or select **Create connection** to create one.
3. Provide the **direct file link**.

Warning

To get the correct URL, right-click the file in SharePoint, select **Preview**, and copy the URL from the browser address bar. Do not use a sharing link.

For connection requirements and setup instructions, see [Ingest files from SharePoint](https://learn.microsoft.com/en-us/azure/databricks/ingestion/sharepoint).

## Additional resources

- [Create a visual data prep in Lakeflow Designer](<build_transformation/_index.md>)
- [Built-in operators in Lakeflow Designer](<built_in_operators/_index.md>)
