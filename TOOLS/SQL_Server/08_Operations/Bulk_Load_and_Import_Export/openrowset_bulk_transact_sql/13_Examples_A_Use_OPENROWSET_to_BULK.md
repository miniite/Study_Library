---
id: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export/openrowset_bulk_transact_sql/13_Examples_A_Use_OPENROWSET_to_BULK"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/functions/openrowset-bulk-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# OPENROWSET BULK (Transact-SQL) - Examples - A. Use OPENROWSET to BULK INSERT file data into a varbinary(max) column

[← File metadata functions](<12_File_metadata_functions.md>) · [Examples - B. Use the OPENROWSET BULK provider with a format file to retrieve rows from a text file →](<14_Examples_B_Use_the_OPENROWSET_BULK.md>) · section 13/33 of [OPENROWSET BULK (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 13/33)** - OPENROWSET BULK function reads data from an external data source.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/functions/openrowset-bulk-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/functions/openrowset-bulk-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** SQL Server only.

The following example creates a small table for demonstration purposes, and inserts file data from a file named `Text1.txt` located in the `C:` root directory into a **varbinary(max)** column.

```sql
CREATE TABLE myTable (
    FileName NVARCHAR(60),
    FileType NVARCHAR(60),
    Document VARBINARY(MAX)
);
GO

INSERT INTO myTable (
    FileName,
    FileType,
    Document
)
SELECT 'Text1.txt' AS FileName,
    '.txt' AS FileType,
    *
FROM OPENROWSET(
    BULK N'C:\Text1.txt',
    SINGLE_BLOB
) AS Document;
GO
```
