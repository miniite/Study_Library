---
id: "TOOLS/SQL_Server/08_Operations/Security/create_credential_transact_sql/02_Remarks"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Security"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-credential-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE CREDENTIAL (Transact-SQL) - Remarks

[← Syntax + Arguments](<01_Syntax_Arguments.md>) · [Examples →](<03_Examples.md>) · section 2/4 of [CREATE CREDENTIAL (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - CREATE CREDENTIAL (Transact-SQL)
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-credential-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-credential-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When IDENTITY is a Windows user, the secret can be the password. The secret is encrypted using the service master key (SMK). If the SMK is regenerated, the secret is re-encrypted using the new SMK.

After creating a credential, you can map it to a SQL Server login by using [CREATE LOGIN](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-login-transact-sql) or [ALTER LOGIN](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-login-transact-sql). A SQL Server login can be mapped to only one credential, but a single credential can be mapped to multiple SQL Server logins. For more information, see [Credentials &#40;Database Engine&#41;](https://learn.microsoft.com/en-us/sql/relational-databases/security/authentication-access/credentials-database-engine). A server-level credential can only be mapped to a login, not to a database user. 

Information about credentials is visible in the [sys.credentials](https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-credentials-transact-sql) catalog view.

If there is no login mapped credential for the provider, the credential mapped to SQL Server service account is used.

A login can have multiple credentials mapped to it as long as they're used with distinctive providers. There must be only one mapped credential per provider per login. The same credential can be mapped to other logins.

## Permissions

Requires **ALTER ANY CREDENTIAL** permission.
