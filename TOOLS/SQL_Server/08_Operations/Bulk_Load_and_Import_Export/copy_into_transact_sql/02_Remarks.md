---
id: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export/copy_into_transact_sql/02_Remarks"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/copy-into-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# COPY INTO (Transact-SQL) - Remarks

[← Syntax + Arguments](<01_Syntax_Arguments.md>) · [Examples →](<03_Examples.md>) · section 2/12 of [COPY INTO (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/12)** - Use the COPY statement in Azure Synapse Analytics and Warehouse in Microsoft Fabric to load data from Azure Storage and OneLake.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/copy-into-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/copy-into-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `COPY` statement accepts only UTF-8 and UTF-16 valid characters for row data and command parameters. The `COPY` statement might incorrectly interpret source files or parameters (such as `ROWTERMINATOR` or `FIELDTERMINATOR`) that use invalid characters and cause unexpected results such as data corruption or other failures. Ensure your source files and parameters are UTF-8 or UTF-16 compliant before you invoke the `COPY` statement.

The `MAXDOP` query hint isn't supported with `COPY INTO`.

To ensure reliable execution, don't change the source files and folders during the `COPY INTO` operation.
- Modifying, deleting, or replacing any referenced files or folders while the command is running can cause the operation to fail or result in inconsistent data ingestion.
- Before executing `COPY INTO`, verify that all source data is stable and won't be altered during the process.

If the source data has greater precision than the destination column definition, the value is truncated, not rounded, for numeric, date, and time types.
