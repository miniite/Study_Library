---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/create_external_table_transact_sql/11_Permissions"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE EXTERNAL TABLE (Transact-SQL) - Permissions

[← Arguments](<10_Arguments.md>) · [Remarks →](<12_Remarks.md>) · section 11/33 of [CREATE EXTERNAL TABLE (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/33)** - CREATE EXTERNAL TABLE (Transact-SQL) creates an external table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Users with access to the external table automatically gain access to the underlying remote tables under the credential given in the external data source definition. Avoid undesired elevation of privileges through the credential of the external data source. Use `GRANT` or `REVOKE` for an external table as if it's a regular table. Once you have defined your external data source and your external tables, you can now use full T-SQL over your external tables.

`CREATE EXTERNAL TABLE` requires these user permissions:

- `CREATE TABLE`
- `ALTER ANY SCHEMA`
- `ALTER ANY EXTERNAL DATA SOURCE`
- `ALTER ANY EXTERNAL FILE FORMAT`
- `CONTROL DATABASE` permissions are required to create only the master key, database scoped credential, and external data source.

The login that creates the external data source must have permission to read and write to the external data source, located in Hadoop or Azure Blob Storage.

> **Important**
> The `ALTER ANY EXTERNAL DATA SOURCE` permission grants any principal the ability to create and modify any external data source object, and therefore, it also grants the ability to access all database scoped credentials on the database. This permission must be considered as highly privileged, and therefore must be granted only to trusted principals in the system.

## Locking

Shared lock on the `SCHEMARESOLUTION` object.
