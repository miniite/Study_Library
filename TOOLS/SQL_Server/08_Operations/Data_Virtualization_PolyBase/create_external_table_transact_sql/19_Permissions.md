---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/create_external_table_transact_sql/19_Permissions"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE EXTERNAL TABLE (Transact-SQL) - Permissions

[← Arguments](<18_Arguments.md>) · [Remarks →](<20_Remarks.md>) · section 19/33 of [CREATE EXTERNAL TABLE (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 19/33)** - CREATE EXTERNAL TABLE (Transact-SQL) creates an external table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Requires these user permissions:

- `CREATE TABLE`
- `ALTER ANY SCHEMA`
- `ALTER ANY EXTERNAL DATA SOURCE`
- `ALTER ANY EXTERNAL FILE FORMAT`
- `CONTROL DATABASE` permissions are required to create only the master key, database scoped credential, and external data source.

The remote login specified in the `DATABASE SCOPED CREDENTIAL` used in the `CREATE EXTERNAL TABLE` command must have **Read** permission on the path specified in the `LOCATION` parameter. If you plan to use this external table to export data to Azure Blob Storage or Azure Data Lake Storage, the login must also have **Write** and **List** permissions on the same path.

> **Important**
> The `ALTER ANY EXTERNAL DATA SOURCE` permission grants any principal the ability to create and modify any external data source object, and therefore, it also grants the ability to access all database scoped credentials on the database. This permission must be considered as highly privileged, and therefore must be granted only to trusted principals in the system.

## Error handling

While executing the `CREATE EXTERNAL TABLE` statement, PolyBase attempts to connect to the external data source. If the attempt to connect fails, the statement fails and the external table isn't created. It can take a minute or more for the command to fail since PolyBase retries the connection before eventually failing the query.
