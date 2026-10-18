---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/guides/01_Find_and_access_data"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/guides/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Data guides - Find and access data

[← overview](<_index.md>) · [Work with data →](<02_Work_with_data.md>) · section 1/5 of [Data guides](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to find, access, and work with data on the Databricks Data + AI Platform.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/guides/](https://learn.microsoft.com/en-us/azure/databricks/guides/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section provides a brief overview of tasks to help you discover data assets available to you. Most of these tasks assume that an admin has configured permissions on data assets. See [Configure data access](#admin-access).

| Feature area | Resources |
| --- | --- |
| Data discovery | For a more detailed overview of data discovery tasks, see [Discover data](<../discover.md>). |
| Catalogs | Catalogs are the top level object in the Unity Catalog data governance model. Use the [Catalog Explorer](<../catalog_explorer.md>) to find table, views, and other data assets. See [Explore database objects](<../database_objects_e3b4c9/_index.md>).   - Standard catalogs contain Unity Catalog schemas, tables, volumes, models, and other database objects. See [Create catalogs](<../create_catalog/_index.md>). - Foreign catalogs contain federated tables from external systems. See [Manage and work with foreign catalogs](<../foreign_catalogs.md>). - The `hive_metastore` catalog object contains tables that use the built-in legacy Hive metastore instead of Unity Catalog for data governance. See [Work with the legacy Hive metastore alongside Unity Catalog](<../../27_Unity_Catalog/hive_metastore/_index.md>). |
| Connected storage | If you have access to compute resources, you can use built-in commands to explore files in connected storage. See [Explore storage and find data files](<../files.md>). |
| Upload local files | By default, users have permissions to upload small data files from your local machine such as CSVs. See [Create or modify a table using file upload](https://learn.microsoft.com/en-us/azure/databricks/ingestion/create-or-modify-table). |
