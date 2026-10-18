---
id: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export/bulk_insert_transact_sql/06_Performance_considerations"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/bulk-insert-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# BULK INSERT (Transact-SQL) - Performance considerations

[← Remarks](<05_Remarks.md>) · [Security →](<07_Security.md>) · section 6/8 of [BULK INSERT (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Transact-SQL reference for the BULK INSERT statement.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/bulk-insert-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/bulk-insert-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If the number of pages to be flushed in a single batch exceeds an internal threshold, a full scan of the buffer pool might occur to identify which pages to flush when the batch commits. This full scan can hurt bulk-import performance. A likely case of exceeding the internal threshold occurs when a large buffer pool is combined with a slow I/O subsystem. To avoid buffer overflows on large machines, either don't use the `TABLOCK` hint (which removes the bulk optimizations) or use a smaller batch size (which preserves the bulk optimizations).

You should test various batch sizes with your data load to find out what works best for you. Keep in mind that the batch size has partial rollback implications. If your process fails and before you use `BULK INSERT` again, you might have to do additional manual work to remove a part of the rows that were inserted successfully, before a failure occurred.

With Azure SQL Database, consider temporarily increasing the performance level of the database or instance before the import if you're importing a large volume of data.
