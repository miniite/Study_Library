---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/create_external_table_as_select_transact_sql/02_Permissions"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-as-select-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE EXTERNAL TABLE AS SELECT (CETAS) (Transact-SQL) - Permissions

[← Syntax + Arguments](<01_Syntax_Arguments.md>) · [Remarks →](<03_Remarks.md>) · section 2/12 of [CREATE EXTERNAL TABLE AS SELECT (CETAS) (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/12)** - CREATE EXTERNAL TABLE AS SELECT (CETAS) creates an external table and then exports, in parallel, the results of a T-SQL SELECT statement.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-as-select-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-as-select-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To run this command, the *database user* needs all of these permissions or memberships:

- **ALTER SCHEMA** permission on the local schema that will contain the new table or membership in the **db_ddladmin** fixed database role.
- **CREATE TABLE** permission or membership in the **db_ddladmin** fixed database role.
- **SELECT** permission on any objects referenced in the *select_criteria*.

 The login needs all of these permissions:

- **ADMINISTER BULK OPERATIONS**
- **ALTER ANY EXTERNAL DATA SOURCE**
- **ALTER ANY EXTERNAL FILE FORMAT**
- In general, you need to have permissions to **List** folder content and **Write** to the LOCATION folder for CETAS.
- In Azure Synapse Analytics, **Write** permission to read and write to the external folder on the Hadoop cluster or in Azure Blob storage.
- In SQL Server 2022 (16.x), it is also required to set proper permissions on the external location. **Write** permission to output the data to the location and **Read** permission to access it.
- For Azure Blob Storage and Azure Data Lake Gen2 the `SHARED ACCESS SIGNATURE` token must be granted the following privileges on the container: **Read**, **Write**, **List**, **Create**.
- For Azure Blog Storage, the `Allowed Services`: `Blob` checkbox must be selected to generate the SAS token.
- For Azure Data Lake Gen2, the `Allowed Services`: `Container` and `Object` checkboxes must be selected to generate the SAS token.

 > **Important**
 > The ALTER ANY EXTERNAL DATA SOURCE permission grants any principal the ability to create and modify any external data source object, so it also grants the ability to access all database scoped credentials on the database. This permission must be considered as highly privileged and must be granted only to trusted principals in the system.

## Error handling

When `CREATE EXTERNAL TABLE AS SELECT` exports data to a text-delimited file, there's no rejection file for rows that fail to export.

When you create the external table, the database attempts to connect to the external location. If the connection fails, the command fails, and the external table is not created. It can take a minute or more for the command to fail because the database retries the connection at least three times.

If `CREATE EXTERNAL TABLE AS SELECT` is canceled or fails, the database makes a one-time attempt to remove any new files and folders already created on the external data source.

In Azure Synapse Analytics, the database reports any Java errors that occur on the external data source during the data export.
