---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/data_virtualization_guide/02_Common_use_cases"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/data-virtualization-guide"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect, query, and export data with PolyBase - Common use cases

[← Platform support](<01_Platform_support.md>) · [Which features are available where? →](<03_Which_features_are_available_where.md>) · section 2/13 of [Connect, query, and export data with PolyBase](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/13)** - Guide to PolyBase and data virtualization across SQL Server, Azure SQL Database, Azure SQL Managed Instance, and SQL database in Microsoft Fabric. Describes feature availability, connection methods, how to choose between OPENROWSET, external tables, and BULK INSERT, type mapping, and quick start examples.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/data-virtualization-guide](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/data-virtualization-guide); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table describes possible usage scenarios.

| Scenario | Use |
| --- | --- |
| **Ad-hoc file exploration** | `OPENROWSET(BULK ...)` |
| **Reusable file querying for BI or reporting** | External tables over files |
| **Cross-database querying** (SQL Server, Oracle, Teradata, MongoDB, ODBC) | PolyBase connectors with external tables |
| **Exporting query results to files** | `CREATE EXTERNAL TABLE AS SELECT` (CETAS) |
| **Bulk ingestion into tables** | `BULK INSERT` or `OPENROWSET(BULK ...)` with `INSERT ... SELECT` |

- For ad hoc file exploration, use `OPENROWSET(BULK ...)` to inspect files without creating a reusable table.
- For reusable file querying in BI or reporting scenarios, use external tables over files to persist a schema and share results across queries.
- For cross-database querying, use PolyBase connectors with external tables to access SQL Server, Oracle, Teradata, MongoDB, or ODBC sources.
- For exporting query results to files, use `CREATE EXTERNAL TABLE AS SELECT` (CETAS) to write Parquet or CSV output outside the database.
- For bulk ingestion into tables, use `BULK INSERT` or `OPENROWSET(BULK ...)` with `INSERT ... SELECT` to load file data into database tables.
