---
id: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export/import_bulk_data_by_using_bulk_insert_or_open/03_INSERT_SELECT_FROM_OPENROWSET_BULK"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/import-export/import-bulk-data-by-using-bulk-insert-or-openrowset-bulk-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use BULK INSERT or OPENROWSET(BULK...) to import data to SQL Server - INSERT...SELECT * FROM OPENROWSET(BULK...) statements - examples

[← OPENROWSET(BULK...) Function](<02_OPENROWSET_BULK_Function.md>) · [Security considerations →](<04_Security_considerations.md>) · section 3/6 of [Use BULK INSERT or OPENROWSET(BULK...) to import data to SQL Server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Find out how to use Transact-SQL statements to bulk import data from a file to a SQL Server or Azure SQL Database table, including security considerations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/import-export/import-bulk-data-by-using-bulk-insert-or-openrowset-bulk-sql-server](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/import-bulk-data-by-using-bulk-insert-or-openrowset-bulk-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- [Examples of bulk import and export of XML documents (SQL Server)](<../examples_of_bulk_import_and_export_of_xml_doc.md>)
- [Keep identity values when bulk importing data (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/keep-identity-values-when-bulk-importing-data-sql-server)
- [Keep nulls or default values during bulk import (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/keep-nulls-or-use-default-values-during-bulk-import-sql-server)
- [Use a format file to bulk import data (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/use-a-format-file-to-bulk-import-data-sql-server)
- [Use character format to import or export data (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/use-character-format-to-import-or-export-data-sql-server)
- [Use a Format File to Skip a Table Column (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/use-a-format-file-to-skip-a-table-column-sql-server)
- [Use a format file to skip a data field (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/use-a-format-file-to-skip-a-data-field-sql-server)
- [Use a format file to map table columns to data-file fields (SQL Server)](https://learn.microsoft.com/en-us/sql/relational-databases/import-export/use-a-format-file-to-map-table-columns-to-data-file-fields-sql-server)
