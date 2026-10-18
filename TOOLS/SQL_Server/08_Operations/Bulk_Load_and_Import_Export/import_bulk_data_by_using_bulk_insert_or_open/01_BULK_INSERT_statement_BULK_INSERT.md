---
id: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export/import_bulk_data_by_using_bulk_insert_or_open/01_BULK_INSERT_statement_BULK_INSERT"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/import-export/import-bulk-data-by-using-bulk-insert-or-openrowset-bulk-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use BULK INSERT or OPENROWSET(BULK...) to import data to SQL Server - BULK INSERT statement + BULK INSERT examples

[← overview](<_index.md>) · [OPENROWSET(BULK...) Function →](<02_OPENROWSET_BULK_Function.md>) · section 1/6 of [Use BULK INSERT or OPENROWSET(BULK...) to import data to SQL Server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Find out how to use Transact-SQL statements to bulk import data from a file to a SQL Server or Azure SQL Database table, including security considerations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/import-export/import-bulk-data-by-using-bulk-insert-or-openrowset-bulk-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/import-bulk-data-by-using-bulk-insert-or-openrowset-bulk-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## BULK INSERT statement

`BULK INSERT` loads data from a data file into a table. This functionality is similar to that provided by the `in` option of the `bcp` command. However, the data file is read by the SQL Server process. For a description of the `BULK INSERT` syntax, see [BULK INSERT (Transact-SQL)](<../bulk_insert_transact_sql/_index.md>).

- [BULK INSERT (Transact-SQL)](<../bulk_insert_transact_sql/_index.md>)
- [Examples of bulk import and export of XML documents (SQL Server)](<../examples_of_bulk_import_and_export_of_xml_doc.md>)
- [Keep identity values when bulk importing data (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/keep-identity-values-when-bulk-importing-data-sql-server)
- [Keep nulls or default values during bulk import (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/keep-nulls-or-use-default-values-during-bulk-import-sql-server)
- [Specify field and row terminators (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/specify-field-and-row-terminators-sql-server)
- [Use a format file to bulk import data (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/use-a-format-file-to-bulk-import-data-sql-server)
- [Use character format to import or export data (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/use-character-format-to-import-or-export-data-sql-server)
- [Use native format to import or export data (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/use-native-format-to-import-or-export-data-sql-server)
- [Use unicode character format to import or export data (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/use-unicode-character-format-to-import-or-export-data-sql-server)
- [Use Unicode Native Format to Import or Export Data (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/use-unicode-native-format-to-import-or-export-data-sql-server)
- [Use a Format File to Skip a Table Column (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/use-a-format-file-to-skip-a-table-column-sql-server)
- [Use a format file to map table columns to data-file fields (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/use-a-format-file-to-map-table-columns-to-data-file-fields-sql-server)
