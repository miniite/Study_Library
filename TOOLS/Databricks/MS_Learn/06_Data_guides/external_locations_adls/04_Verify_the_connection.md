---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/external_locations_adls/04_Verify_the_connection"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/external-locations-adls"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to an Azure Data Lake Storage Gen2 (ADLS Gen2) external location - Verify the connection

[← Create an external location for an ADLS Gen2 container](<03_Create_an_external_location_for_an.md>) · [overview ↑](<_index.md>) · section 4/4 of [Connect to an Azure Data Lake Storage Gen2 (ADLS Gen2) external location](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how to use Unity Catalog to connect to an Azure Data Lake Storage Gen2 external location from Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/external-locations-adls](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/external-locations-adls); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To verify that you've successfully created the external location, try to read a file from the external location. For example, suppose that you have an external location `abfss://mycontainer@mystorageaccount.dfs.core.windows.net/` containing a CSV file named `example.csv`. To read from the `abfss://mycontainer@mystorageaccount.dfs.core.windows.net/example.csv` file, follow these steps:

1. In the sidebar, click ![Notebook icon.](<../../_media/notebookicon_17a6eb_3395a3.svg>) **Workspace**.
2. Click **Create**, then select **Notebook**.
3. Run the following Python code snippet:

   ```python
   display(dbutils.fs.ls('abfss://mycontainer@mystorageaccount.dfs.core.windows.net/'))
   ```

   This displays a list of file paths in the external location. In this example, the `abfss://mycontainer@mystorageaccount.dfs.core.windows.net/example.csv` file appears in the output.
4. To read a specific file in the external location, run the following Python code snippet:

   ```python
   spark.read.format("csv") \
      .option("header", "true") \
      .option("delimiter", ";") \
      .load('abfss://mycontainer@mystorageaccount.dfs.core.windows.net/example.csv') \
      .display()
   ```

   This displays the data in the `abfss://mycontainer@mystorageaccount.dfs.core.windows.net/example.csv` file.

## Next steps

- Grant other users permission to use external locations. See [Manage external locations](<../manage_external_locations/_index.md>).
- Define managed storage locations using external locations. See [Specify a managed storage location in Unity Catalog](<../managed_storage.md>).
- Define external tables using external locations. See [Work with external tables](<../../21_Tables/external.md>).
- Define external volumes using external locations. See [What are Unity Catalog volumes?](<../volumes/_index.md>).
