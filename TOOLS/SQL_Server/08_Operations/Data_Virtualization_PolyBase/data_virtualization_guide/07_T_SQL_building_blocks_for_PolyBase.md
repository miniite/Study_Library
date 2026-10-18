---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/data_virtualization_guide/07_T_SQL_building_blocks_for_PolyBase"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/data-virtualization-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect, query, and export data with PolyBase - T-SQL building blocks for PolyBase

[← Quick start examples](<06_Quick_start_examples.md>) · [T-SQL building blocks for PolyBase - When do you need CREATE MASTER KEY? →](<08_T_SQL_building_blocks_for_PolyBase.md>) · section 7/13 of [Connect, query, and export data with PolyBase](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/13)** - Guide to PolyBase and data virtualization across SQL Server, Azure SQL Database, Azure SQL Managed Instance, and SQL database in Microsoft Fabric. Describes feature availability, connection methods, how to choose between OPENROWSET, external tables, and BULK INSERT, type mapping, and quick start examples.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/data-virtualization-guide](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/data-virtualization-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before implementing any scenario, understand the core T-SQL objects that PolyBase uses and how they fit together:

![Diagram showing PolyBase Transact-SQL objects and their relationships.](<../../../_media/polybase_transact_sql_objects_2905f3.png>)
Diagram showing PolyBase T-SQL objects and their relationships, from authentication (database master key, credentials) through data sources and file formats to query methods (External Table, OPENROWSET, BULK INSERT, CETAS).

- For external data source syntax, see [CREATE EXTERNAL DATA SOURCE](<../create_external_data_source_transact_sql/_index.md>).
- For external file format syntax, see [CREATE EXTERNAL FILE FORMAT](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-file-format-transact-sql).
- For external table syntax, see [CREATE EXTERNAL TABLE](<../create_external_table_transact_sql/_index.md>).
- For ad hoc data access syntax, see [OPENROWSET](https://learn.microsoft.com/en-us/sql/t-sql/functions/openrowset-transact-sql).
- For CETAS syntax, see [CREATE EXTERNAL TABLE AS SELECT (CETAS)](<../create_external_table_as_select_transact_sql/_index.md>).

For a full Transact-SQL reference for all objects, see [PolyBase Transact-SQL reference](<../polybase_t_sql_objects.md>).

> **Important**
> **Check the data type mapping for your external file format.** When you create an external file format, or query files using `OPENROWSET`, PolyBase automatically maps source data types (Parquet, CSV, Delta, Oracle, Teradata, MongoDB) to SQL Server data types. Mismatched types can cause silent truncation, precision loss, or query errors. For example, a Parquet `DECIMAL(38,18)` maps to `DECIMAL(18,0)`. Review the mapping tables before you define external table columns or a `WITH` clause. For the complete reference, see [Type mapping with PolyBase](<../polybase_type_mapping.md>).
