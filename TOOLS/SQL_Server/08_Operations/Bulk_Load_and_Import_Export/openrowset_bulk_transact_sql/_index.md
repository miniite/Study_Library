---
id: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export/openrowset_bulk_transact_sql"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/functions/openrowset-bulk-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# OPENROWSET BULK (Transact-SQL)

**Learn page, split into 33 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/t-sql/functions/openrowset-bulk-transact-sql)

<!-- explainer:start -->
> **From Microsoft Learn** - OPENROWSET BULK function reads data from an external data source.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/functions/openrowset-bulk-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/functions/openrowset-bulk-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

The `OPENROWSET` function reads data from one or many files and returns the content as a rowset. Depending on the service, the file might be stored in Azure Blob Storage, Azure Data Lake storage, on-premises disk, network shares, and more. You can read various file formats such as text/CSV, Parquet, or JSON-lines.

You can reference the `OPENROWSET` function in the `FROM` clause of a query as if it were a table name. Use it to read data in a `SELECT` statement, or to update target data in the `UPDATE`, `INSERT`, `DELETE`, `MERGE`, `CTAS`, or `CETAS` statements.

- Use `OPENROWSET(BULK)` to read data from external data files. 
- Use `OPENROWSET` without `BULK` to read from another database engine. For more information, see [OPENROWSET (Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/functions/openrowset-transact-sql).

> **Tip**
> This article and the `OPENROWSET(BULK)` syntax differ on different platforms of the [SQL Database Engine](https://learn.microsoft.com/en-us/sql/database-engine/sql-database-engine).
> 
> For Microsoft Fabric Data Warehouse syntax, [select Fabric Data Warehouse in the version dropdown list](<_index.md>).

Details and links to similar examples on other platforms:

- For more information on `OPENROWSET` in Azure SQL Database, see [Data virtualization with Azure SQL Database](https://learn.microsoft.com/en-us/azure/azure-sql/database/data-virtualization-overview?view=azuresql-db&preserve-view=true).
- For more information on `OPENROWSET` in Azure SQL Managed Instance, see [Data virtualization with Azure SQL Managed Instance](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/data-virtualization-overview?view=azuresql-mi&preserve-view=true#query-data-sources-using-openrowset).
- For information and examples with serverless SQL pools in Azure Synapse, see [How to use OPENROWSET using serverless SQL pool in Azure Synapse Analytics](https://learn.microsoft.com/en-us/azure/synapse-analytics/sql/develop-openrowset).
- Dedicated SQL pools in Azure Synapse don't support the `OPENROWSET` function.

![](<../../../_media/topic_link_icon_370444.svg>) [Transact-SQL syntax conventions](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/transact-sql-syntax-conventions-transact-sql)

## Sections (read in order)

1. [Syntax](<01_Syntax.md>)
2. [Arguments](<02_Arguments.md>)
3. [Arguments - BULK](<03_Arguments_BULK.md>)
4. [Arguments - File format options](<04_Arguments_File_format_options.md>)
5. [Arguments - Text/CSV options](<05_Arguments_Text_CSV_options.md>)
6. [Arguments - Error handling options](<06_Arguments_Error_handling_options.md>)
7. [Arguments - Data processing options](<07_Arguments_Data_processing_options.md>)
8. [Arguments - Content options](<08_Arguments_Content_options.md>)
9. [Arguments - WITH schema](<09_Arguments_WITH_schema.md>)
10. [Permissions](<10_Permissions.md>)
11. [Remarks](<11_Remarks.md>)
12. [File metadata functions](<12_File_metadata_functions.md>)
13. [Examples - A. Use OPENROWSET to BULK INSERT file data into a varbinary(max) column](<13_Examples_A_Use_OPENROWSET_to_BULK.md>)
14. [Examples - B. Use the OPENROWSET BULK provider with a format file to retrieve rows from a text file](<14_Examples_B_Use_the_OPENROWSET_BULK.md>)
15. [Examples - C. Specify a format file and code page](<15_Examples_C_Specify_a_format_file_a.md>)
16. [Examples - D. Access data from a CSV file with a format file](<16_Examples_D_Access_data_from_a_CSV.md>)
17. [Examples - E. Access data from a CSV file without a format file](<17_Examples_E_Access_data_from_a_CSV.md>)
18. [Examples - F. Access data from a file stored on Azure Blob Storage](<18_Examples_F_Access_data_from_a_file.md>)
19. [Examples - G. Import into a table from a file stored on Azure Blob Storage](<19_Examples_G_Import_into_a_table_fro.md>)
20. [Examples - H. Use a managed identity for an external source](<20_Examples_H_Use_a_managed_identity.md>)
21. [Examples - I. Use OPENROWSET to access several Parquet files using S3-compatible object storage](<21_Examples_I_Use_OPENROWSET_to_acces.md>)
22. [Examples - J. Use OPENROWSET to access several Delta tables from Azure Data Lake Gen2](<22_Examples_J_Use_OPENROWSET_to_acces.md>)
23. [Examples - K. Use OPENROWSET to query public-anonymous dataset](<23_Examples_K_Use_OPENROWSET_to_query.md>)
24. [Examples - A. Read a parquet file from Azure Blob Storage](<24_Examples_A_Read_a_parquet_file_fro.md>)
25. [Examples - B. Read a custom CSV file](<25_Examples_B_Read_a_custom_CSV_file.md>)
26. [Examples - C. Specify the file column schema while reading a file](<26_Examples_C_Specify_the_file_column.md>)
27. [Examples - D. Read partitioned data sets](<27_Examples_D_Read_partitioned_data_s.md>)
28. [Examples - E. Specify the file column schema while reading a JSONL file](<28_Examples_E_Specify_the_file_column.md>)
29. [Examples - More examples](<29_Examples_More_examples.md>)
30. [Examples - A. Use OPENROWSET to read a CSV file from a Fabric Lakehouse](<30_Examples_A_Use_OPENROWSET_to_read.md>)
31. [Examples - B. Use OPENROWSET to read a file from a Fabric Lakehouse and insert data into a new table](<31_Examples_B_Use_OPENROWSET_to_read.md>)
32. [Examples - More examples](<32_Examples_More_examples.md>)
33. [Related content](<33_Related_content.md>)
