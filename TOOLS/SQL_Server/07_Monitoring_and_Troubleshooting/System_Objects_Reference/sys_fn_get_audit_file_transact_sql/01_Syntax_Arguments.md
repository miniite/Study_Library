---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference/sys_fn_get_audit_file_transact_sql/01_Syntax_Arguments"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/sys-fn-get-audit-file-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# sys.fn_get_audit_file (Transact-SQL) - Syntax + Arguments

[← overview](<_index.md>) · [Tables returned →](<02_Tables_returned.md>) · section 1/7 of [sys.fn_get_audit_file (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - The sys.fn_get_audit_file system function returns information from an audit file created by a server audit in SQL Server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/sys-fn-get-audit-file-transact-sql](https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/sys-fn-get-audit-file-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Syntax

```syntaxsql
fn_get_audit_file ( file_pattern ,
    { default | initial_file_name | NULL } ,
    { default | audit_record_offset | NULL } )
```

#### *file_pattern*

Specifies the directory or path and file name for the audit file set to be read. Type is **nvarchar(260)**.

Passing a path without a file name pattern generates an error.

**SQL Server**

This argument must include both a path (drive letter or network share) and a file name that can include a wildcard. A single asterisk (*) can be used to collect multiple files from an audit file set. For example:

- `\<path>\*` - Collect all audit files in the specified location.

- `<path>\LoginsAudit_{GUID}*` - Collect all audit files that have the specified name and GUID pair.

- `<path>\LoginsAudit_{GUID}_00_29384.sqlaudit` - Collect a specific audit file.

**Azure SQL Database**

This argument is used to specify a blob URL (including the storage endpoint and container). While it doesn't support an asterisk wildcard, you can use a partial file (blob) name prefix (instead of the full blob name) to collect multiple files (blobs) that begin with this prefix. For example:

- `<Storage_endpoint>/<Container>/<ServerName>/<DatabaseName>/` - collects all audit files (blobs) for the specific database.

- `<Storage_endpoint>/<Container>/<ServerName>/<DatabaseName>/<AuditName>/<CreationDate>/<FileName>.xel` - collects a specific audit file (blob).

**Fabric**

This argument is used to specify a blob URL (including the storage endpoint and container in Fabric OneLake). While it doesn't support an asterisk wildcard, you can use a partial file (blob) name prefix (instead of the full blob name) to collect multiple files (blobs) that begin with this prefix. For example:

- `https://onelake.blob.fabric.microsoft.com/<fabric workspace id>/<item id>/Audit/sqldbauditlogs/` 

---

#### *initial_file_name*

Specifies the path and name of a specific file in the audit file set to start reading audit records from. Type is **nvarchar(260)**.

The *initial_file_name* argument must contain valid entries or must contain either the `default` or `NULL` value.

#### *audit_record_offset*

Specifies a known location with the file specified for the *initial_file_name*. When this argument is used, the function starts reading at the first record of the buffer immediately following the specified offset.

The *audit_record_offset* argument must contain valid entries or must contain either the `default` or `NULL` value. Type is **bigint**.
