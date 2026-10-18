---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/volume_files/01_Methods_for_managing_files_in_volu"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/volumes/volume-files"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with files in Unity Catalog volumes - Methods for managing files in volumes

[← overview](<_index.md>) · [Use Catalog Explorer →](<02_Use_Catalog_Explorer.md>) · section 1/6 of [Work with files in Unity Catalog volumes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn about how to manage files in Unity Catalog volumes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/volumes/volume-files](https://learn.microsoft.com/en-us/azure/databricks/volumes/volume-files); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For quick examples of each method, see [Work with files in Unity Catalog volumes](<../files_9adc0c/_index.md>).

| Interface | Description |
| --- | --- |
| [Catalog Explorer UI](#use-catalog-explorer) | Interactive file management through the Azure Databricks workspace |
| [Programmatic access](#programmatically-work-with-files-in-volumes) | Read and write files using Apache Spark, Pandas, or SQL |
| [Databricks utilities](#utility-commands-for-files-in-volumes) | File operations using `dbutils.fs` or magic commands (`%fs`, `%sh`) in notebooks |
| [List and query files](#list-and-query-files-in-volumes-with-sql) | Query file metadata using `READ_FILES` and filter by properties |
| [SQL commands](#sql-commands-for-files-in-volumes) | File operations using SQL keywords (`LIST`, `PUT INTO`, `GET`, `REMOVE`) and connectors |
| [Databricks CLI](#manage-files-in-volumes-with-the-databricks-cli) | Command-line operations using `databricks fs` commands |
| [SDKs](#manage-files-in-volumes-with-sdks) | File operations using Python, Java, or Go SDKs |
| [REST API](#manage-files-in-volumes-with-the-rest-api) | Direct API access for custom integrations |
