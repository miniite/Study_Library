---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference/sys_fn_get_audit_file_transact_sql/03_Remarks"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/sys-fn-get-audit-file-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# sys.fn_get_audit_file (Transact-SQL) - Remarks

[← Tables returned](<02_Tables_returned.md>) · [Permissions →](<04_Permissions.md>) · section 3/7 of [sys.fn_get_audit_file (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - The sys.fn_get_audit_file system function returns information from an audit file created by a server audit in SQL Server.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/sys-fn-get-audit-file-transact-sql](https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/sys-fn-get-audit-file-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- If the *file_pattern* argument passed to `fn_get_audit_file` references a path or file that doesn't exist, or if the file isn't an audit file, the `MSG_INVALID_AUDIT_FILE` error message is returned.

- `fn_get_audit_file` can't be used when the audit is created with the `APPLICATION_LOG`, `SECURITY_LOG`, or `EXTERNAL_MONITOR` options.
