---
id: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export/bulk_insert_transact_sql/07_Security"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Bulk_Load_and_Import_Export"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/bulk-insert-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# BULK INSERT (Transact-SQL) - Security

[← Performance considerations](<06_Performance_considerations.md>) · [Examples →](<08_Examples.md>) · section 7/8 of [BULK INSERT (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Transact-SQL reference for the BULK INSERT statement.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/bulk-insert-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/bulk-insert-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Security account delegation (impersonation)

If a user uses a SQL Server login, the security profile of the SQL Server process account is used. A login using SQL Server authentication can't be authenticated outside of the Database Engine. Therefore, when a `BULK INSERT` command is initiated by a login using SQL Server authentication, the connection to the data is made using the security context of the SQL Server process account (the account used by the SQL Server Database Engine service).

To successfully read the source data, you must grant the account used by the SQL Server Database Engine, access to the source data. In contrast, if a SQL Server user logs on by using Windows Authentication, the user can read only those files that can be accessed by the user account, regardless of the security profile of the SQL Server process.

When executing the `BULK INSERT` statement by using **sqlcmd** or **osql**, from one computer, inserting data into SQL Server on a second computer, and specifying a *data_file* on third computer by using a UNC path, you might receive a 4861 error.

To resolve this error, use SQL Server Authentication and specify a SQL Server login that uses the security profile of the SQL Server process account, or configure Windows to enable security account delegation. For information about how to enable a user account to be trusted for delegation, see Windows Help.

For more information about this and other security considerations for using `BULK INSERT`, see [Use BULK INSERT or OPENROWSET(BULK...) to import data to SQL Server](<../import_bulk_data_by_using_bulk_insert_or_open/_index.md>).

When importing from Azure Storage and the data isn't public (anonymous access), create a [DATABASE SCOPED CREDENTIAL](<../../Security/create_database_scoped_credential_transact_sq/_index.md>) based on a SAS key encrypted with a [database master key](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-master-key-transact-sql) (DMK), and then create an [external database source](<../../Data_Virtualization_PolyBase/create_external_data_source_transact_sql/_index.md>) for use in your `BULK INSERT` command.

Alternatively, create a [DATABASE SCOPED CREDENTIAL](<../../Security/create_database_scoped_credential_transact_sq/_index.md>) based on `MANAGED IDENTITY` to authorize requests for data access in non-public storage accounts. When using `MANAGED IDENTITY`, Azure Storage must grant permissions to the managed identity of the instance by adding the **Storage Blob Data Contributor** built-in Azure role-based access control (RBAC) role that provides read/write access to the managed identity for the necessary Azure Storage containers. Azure SQL Managed Instance have a system assigned managed identity, and can also have one or more user-assigned managed identities. You can use either system-assigned managed identities or user-assigned managed identities to authorize the requests. For authorization, the `default` identity of the managed instance would be used (that is, the primary user-assigned managed identity, or system-assigned managed identity if user-assigned managed identity isn't specified). For an example, see [Import data from a file in Azure Storage](#f-import-data-from-a-file-in-azure-storage).

> **Important**
> Managed Identity applies to Azure SQL, and SQL Server 2025 (17.x) and later versions.

### Permissions

The following permissions apply to the location where the data is being bulk-imported (the target).

Requires `INSERT` and `ADMINISTER BULK OPERATIONS` permissions. In Azure SQL Database, `INSERT` and `ADMINISTER DATABASE BULK OPERATIONS` permissions are required.

Starting with SQL Server 2022 (16.x) Cumulative Update 24 (CU24) and SQL Server 2025 (17.x) Cumulative Update 3 (CU3), SQL Server on Linux supports the `ADMINISTER BULK OPERATIONS` permission and the **bulkadmin** role. In earlier versions, only the **sysadmin** role can perform bulk inserts for SQL Server on Linux. For more information, see [Configure bulk import operations for SQL Server on Linux](https://learn.microsoft.com/en-us/sql/linux/sql-server-linux-bulk-operations).

Additionally, `ALTER TABLE` permission is required if one or more of the following conditions is true:

- Constraints exist and the `CHECK_CONSTRAINTS` option isn't specified.

  Disabling constraints is the default behavior. To check constraints explicitly, use the `CHECK_CONSTRAINTS` option.

- Triggers exist and the `FIRE_TRIGGER` option isn't specified.

  By default, triggers aren't fired. To fire triggers explicitly, use the `FIRE_TRIGGER` option.

- You use the `KEEPIDENTITY` option to import identity value from data file.
