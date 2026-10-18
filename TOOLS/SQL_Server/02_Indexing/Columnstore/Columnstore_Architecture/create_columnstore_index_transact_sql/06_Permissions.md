---
id: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture/create_columnstore_index_transact_sql/06_Permissions"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Columnstore/Columnstore_Architecture"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-columnstore-index-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE COLUMNSTORE INDEX (Transact-SQL) - Permissions

[← Arguments - CREATE [NONCLUSTERED] COLUMNSTORE INDEX](<05_Arguments_CREATE_NONCLUSTERED_COLU.md>) · [Filtered indexes →](<07_Filtered_indexes.md>) · section 6/12 of [CREATE COLUMNSTORE INDEX (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/12)** - CREATE COLUMNSTORE INDEX converts a rowstore table to a clustered columnstore index, or creates a nonclustered columnstore index.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-columnstore-index-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-columnstore-index-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Requires ALTER permission on the table.

<a id="GenRemarks"></a>

## Remarks

You can create a columnstore index on a temporary table. When the table is dropped or the session ends, the index is also dropped.

In Fabric SQL database, tables with clustered columnstore indexes aren't [mirrored to Fabric OneLake](https://learn.microsoft.com/en-us/fabric/database/sql/mirroring-overview).
