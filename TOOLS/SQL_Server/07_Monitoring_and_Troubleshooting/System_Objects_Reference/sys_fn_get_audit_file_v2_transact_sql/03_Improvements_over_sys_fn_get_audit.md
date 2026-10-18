---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference/sys_fn_get_audit_file_v2_transact_sql/03_Improvements_over_sys_fn_get_audit"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/sys-fn-get-audit-file-v2-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# sys.fn_get_audit_file_v2 (Transact-SQL) - Improvements over sys.fn_get_audit_file

[← Table returned](<02_Table_returned.md>) · [Permissions →](<04_Permissions.md>) · section 3/7 of [sys.fn_get_audit_file_v2 (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - The sys.fn_get_audit_file_v2 system function replaces sys.fn_get_audit_file, and returns information from an audit file created by a server audit.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/sys-fn-get-audit-file-v2-transact-sql](https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/sys-fn-get-audit-file-v2-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `sys.fn_get_audit_file_v2` function offers a substantial improvement over the older [sys.fn_get_audit_file](<../sys_fn_get_audit_file_transact_sql/_index.md>) by introducing efficient time-based filtering at both the file and record levels. This optimization is particularly beneficial for queries targeting smaller time ranges and can help maintain performance in multi-database environments.

### Dual-level filtering

**File-level filtering**: The function first filters the files based on the specified time range, reducing the number of files that need to be scanned.

**Record-level filtering**: It then applies filtering within the selected files to extract only the relevant records.

### Performance enhancements

The performance improvements are primarily dependent on the rollover time of the blob files and the queried time range. Assuming a uniform distribution of audit records:

- **Reduced load**: By minimizing the number of files and records to scan, it reduces the load on the system and improves query response times.

- **Scalability**: Helps maintain performance even as the number of databases increases, though the net improvement might be less pronounced in environments with a high number of databases.

## Remarks

If the *file_pattern* argument passed to `fn_get_audit_file_v2` references a path or file that doesn't exist, or if the file isn't an audit file, the `MSG_INVALID_AUDIT_FILE` error message is returned.

The `fn_get_audit_file_v2` function can't be used when the audit is created with the `APPLICATION_LOG`, `SECURITY_LOG`, or `EXTERNAL_MONITOR` options.

Currently in Fabric Data Warehouse, you cannot access individual files, only the audit folder. The following arguments are not supported for SQL Audit on a warehouse item: `file_pattern`, `initial_file_name`, `audit_record_offset`.
