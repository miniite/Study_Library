---
id: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export/openrowset_bulk_transact_sql/10_Permissions"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/functions/openrowset-bulk-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# OPENROWSET BULK (Transact-SQL) - Permissions

[← Arguments - WITH schema](<09_Arguments_WITH_schema.md>) · [Remarks →](<11_Remarks.md>) · section 10/33 of [OPENROWSET BULK (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/33)** - OPENROWSET BULK function reads data from an external data source.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/functions/openrowset-bulk-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/functions/openrowset-bulk-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To use `OPENROWSET` with external data sources, you need the following permissions:

- `ADMINISTER DATABASE BULK OPERATIONS`
  or
- `ADMINISTER BULK OPERATIONS`

The following T-SQL example grants `ADMINISTER DATABASE BULK OPERATIONS` to a principal.

```sql
GRANT ADMINISTER DATABASE BULK OPERATIONS TO [<principal_name>];
```

If the target storage account is private, you must also assign membership in the **Storage Blob Data Reader** role (or higher) to the principal at the container or storage account level.
