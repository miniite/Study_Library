---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_get_started"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-get-started"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Get started with PolyBase in SQL Server 2022

**Learn page, split into 9 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-get-started)

<!-- explainer:start -->
> **From Microsoft Learn** - A tutorial for getting started with PolyBase in SQL Server 2022.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-get-started](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-get-started); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) SQL Server 2016 (13.x) and later versions on Windows ![](<../../../_media/yes_icon_81c697.svg>) SQL Server 2017 (14.x) and later versions on Linux

This article guides you through a tutorial of working with multiple folders and files with PolyBase in SQL Server 2022 (16.x). This set of tutorial queries demonstrates various features of PolyBase.

[Data virtualization with PolyBase in SQL Server](<../overview/_index.md>) allows you to take advantage of metadata file functions to query multiple folders, files or perform folder elimination. The combination of schema discovery with folder and file elimination is a powerful capability that allows SQL to fetch just the required data from any Azure Storage Account or S3-compatible object storage solution.

## Sections (read in order)

1. [Prerequisites + Sample data sets](<01_Prerequisites_Sample_data_sets.md>)
2. [External data source](<02_External_data_source.md>)
3. [Query data sources using OPENROWSET](<03_Query_data_sources_using_OPENROWSE.md>)
4. [Query multiple files and folders](<04_Query_multiple_files_and_folders.md>)
5. [Schema inference](<05_Schema_inference.md>)
6. [File metadata functions](<06_File_metadata_functions.md>)
7. [Create view on top of OPENROWSET](<07_Create_view_on_top_of_OPENROWSET.md>)
8. [External tables](<08_External_tables.md>)
9. [External data sources](<09_External_data_sources.md>)
