---
id: "TOOLS/SQL_Server/08_Operations/Security/create_database_scoped_credential_transact_sq/02_Remarks"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Security"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-database-scoped-credential-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE DATABASE SCOPED CREDENTIAL (Transact-SQL) - Remarks

[← Syntax + Arguments](<01_Syntax_Arguments.md>) · [Examples →](<03_Examples.md>) · section 2/3 of [CREATE DATABASE SCOPED CREDENTIAL (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Creates a database credential used by the database to access to the external location, anytime the database is performing an operation that requires access.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-database-scoped-credential-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-database-scoped-credential-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A database scoped credential is a record that contains the authentication information that is required to connect to a resource outside SQL Server. Most credentials include a Windows user and password.

To protect the sensitive information inside the database scoped credential, a database master key (DMK) is required. The DMK is a symmetric key that encrypts the secret in the database scoped credential. The database must have a DMK before you can create any database scoped credentials. Encrypt the DMK with a strong password. Azure SQL Database creates a DMK with a strong, randomly selected password as part of creating the database scoped credential, or as part of creating a server audit.

Users can't create the DMK on a logical `master` database. The DMK password is unknown to Microsoft and not discoverable after creation. Create a DMK before creating a database scoped credential. For more information, see [CREATE MASTER KEY](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-master-key-transact-sql).

When `IDENTITY` is a Windows user, the secret can be the password. The secret is encrypted with the service master key (SMK). If you regenerate the SMK, the secret is re-encrypted with the new SMK.

When granting permissions for a shared access signature (SAS) for use with a PolyBase external table, select both **Container** and **Object** as allowed resource types. If you don't grant these permissions, you might receive error 16535 or 16561 when attempting to access the external table.

For information about database scoped credentials, see the [sys.database_scoped_credentials](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-database-scoped-credentials-transact-sql) catalog view.

Here are some applications of database scoped credentials:

- SQL Server uses a database scoped credential to access non-public Azure Blob Storage or Kerberos-secured Hadoop clusters with PolyBase. For more information, see [CREATE EXTERNAL DATA SOURCE](<../../Data_Virtualization_PolyBase/create_external_data_source_transact_sql/_index.md>).

- Azure Synapse Analytics uses a database scoped credential to access non-public Azure Blob Storage with PolyBase. For more information, see [CREATE EXTERNAL DATA SOURCE](<../../Data_Virtualization_PolyBase/create_external_data_source_transact_sql/_index.md>). For more information about Azure Synapse storage authentication, see [Use external tables with Synapse SQL](https://learn.microsoft.com/en-us/azure/synapse-analytics/sql/develop-tables-external-tables).

- SQL Database uses database scoped credentials for its [elastic query](https://learn.microsoft.com/en-us/azure/azure-sql/database/elastic-query-overview) feature, which allows queries across multiple database shards.

- SQL Database uses database scoped credentials to write extended event files to Azure Blob Storage.

- SQL Database uses database scoped credentials for elastic pools. For more information, see [Elastic pools help you manage and scale multiple databases in Azure SQL Database](https://learn.microsoft.com/en-us/azure/azure-sql/database/elastic-pool-overview)

- [BULK INSERT](<../../Bulk_Load_and_Import_Export/bulk_insert_transact_sql/_index.md>) and [OPENROWSET](https://learn.microsoft.com/en-us/sql/t-sql/functions/openrowset-transact-sql) use database scoped credentials to access data from Azure Blob Storage. For more information, see [Examples of bulk access to data in Azure Blob Storage](<../../Bulk_Load_and_Import_Export/examples_of_bulk_access_to_data_in_azure_blob.md>).

- Use database scoped credentials with [PolyBase](<../../Data_Virtualization_PolyBase/overview/_index.md>) and [Azure SQL Managed Instance data virtualization](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/data-virtualization-overview?view=azuresqlmi-current&preserve-view=true) features.

- For `BACKUP TO URL` and `RESTORE FROM URL`, use a server-level credential via [CREATE CREDENTIAL](<../create_credential_transact_sql/_index.md>) instead.

- Use database scoped credentials with [CREATE EXTERNAL MODEL](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-model-transact-sql#credential)

## Permissions

Requires `CONTROL` permission on the database.
