---
id: "TOOLS/SQL_Server/08_Operations/Security/create_credential_transact_sql"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Security"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-credential-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE CREDENTIAL (Transact-SQL)

**Learn page, split into 4 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-credential-transact-sql)

<!-- explainer:start -->
> **From Microsoft Learn** - CREATE CREDENTIAL (Transact-SQL)
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-credential-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-credential-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

Creates a server-level credential. A credential is a record that contains the authentication information that is required to connect to a resource outside SQL Server. Most credentials include a Windows user and password. For example, saving a database backup to some location might require SQL Server to provide special credentials to access that location. For more information, see [Credentials (Database Engine)](https://learn.microsoft.com/en-us/sql/relational-databases/security/authentication-access/credentials-database-engine).

> **Note**
> To make the credential at the database-level use [CREATE DATABASE SCOPED CREDENTIAL &#40;Transact-SQL&#41;](<../create_database_scoped_credential_transact_sq/_index.md>).
> Create a server-level credential with `CREATE CREDENTIAL` when you need to use the same credential for multiple databases on the server.
>
> - Create a database scoped credential with `CREATE DATABASE SCOPED CREDENTIAL` to make the database more portable. When a database is moved to a new server, the database scoped credential will move with it.
> - Use database scoped credentials on SQL Database.
> - Use database scoped credentials with [PolyBase](<../../Data_Virtualization_PolyBase/overview/_index.md>) and [Azure SQL Managed Instance data virtualization](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/data-virtualization-overview?view=azuresqlmi-current&preserve-view=true) features.

![](<../../../_media/topic_link_icon_370444.svg>) [Transact-SQL syntax conventions](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/transact-sql-syntax-conventions-transact-sql)

## Sections (read in order)

1. [Syntax + Arguments](<01_Syntax_Arguments.md>)
2. [Remarks](<02_Remarks.md>)
3. [Examples](<03_Examples.md>)
4. [Related content](<04_Related_content.md>)
