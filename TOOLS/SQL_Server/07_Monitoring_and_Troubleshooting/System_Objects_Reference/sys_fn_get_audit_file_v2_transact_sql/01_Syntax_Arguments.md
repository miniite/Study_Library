---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference/sys_fn_get_audit_file_v2_transact_sql/01_Syntax_Arguments"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/sys-fn-get-audit-file-v2-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# sys.fn_get_audit_file_v2 (Transact-SQL) - Syntax + Arguments

[← overview](<_index.md>) · [Table returned →](<02_Table_returned.md>) · section 1/7 of [sys.fn_get_audit_file_v2 (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - The sys.fn_get_audit_file_v2 system function replaces sys.fn_get_audit_file, and returns information from an audit file created by a server audit.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/sys-fn-get-audit-file-v2-transact-sql](https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/sys-fn-get-audit-file-v2-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Syntax

```syntaxsql
fn_get_audit_file_v2 ( file_pattern
    , { default | initial_file_name | NULL }
    , { default | audit_record_offset | NULL }
    , { default | start time | NULL }
    , { default | end time | NULL } )
```

#### *file_pattern*

**Applies to:** Azure SQL Database only

Specifies the directory or path and file name for the audit file set to be read. *file_pattern* is **nvarchar(260)**.

Passing a path without a file name pattern generates an error.

This argument is used to specify a blob URL (including the storage endpoint and container). While it doesn't support an asterisk wildcard, you can use a partial file (blob) name prefix (instead of the full blob name) to collect multiple files (blobs) that begin with this prefix. For example:

- `<Storage_endpoint>/<Container>/<ServerName>/<DatabaseName>/` - collects all audit files (blobs) for the specific database.

- `<Storage_endpoint>/<Container>/<ServerName>/<DatabaseName>/<AuditName>/<CreationDate>/<FileName>.xel` - collects a specific audit file (blob).

#### *initial_file_name*

**Applies to:** Azure SQL Database only

Specifies the path and name of a specific file in the audit file set to start reading audit records from. *initial_file_name* is **nvarchar(260)**.

The *initial_file_name* argument must contain valid entries or must contain either the `default` or `NULL` value.

#### *audit_record_offset*

**Applies to:** Azure SQL Database only

Specifies a known location with the file specified for the *initial_file_name*. When this argument is used, the function starts reading at the first record of the buffer immediately following the specified offset.

The *audit_record_offset* argument must contain valid entries or must contain either the `default` or `NULL` value. *audit_record_offset* is **bigint**.

#### *start_time*

The start time for filtering the logs. Records before this time are excluded.

#### *end_time*

The end time for filtering the logs. Records after this time are excluded.
