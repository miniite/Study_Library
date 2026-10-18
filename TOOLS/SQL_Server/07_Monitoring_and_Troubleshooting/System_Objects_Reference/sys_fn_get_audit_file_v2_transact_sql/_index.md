---
id: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference/sys_fn_get_audit_file_v2_transact_sql"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/07_Monitoring_and_Troubleshooting/System_Objects_Reference"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/sys-fn-get-audit-file-v2-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# sys.fn_get_audit_file_v2 (Transact-SQL)

**Learn page, split into 7 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/sys-fn-get-audit-file-v2-transact-sql)

<!-- explainer:start -->
> **From Microsoft Learn** - The sys.fn_get_audit_file_v2 system function replaces sys.fn_get_audit_file, and returns information from an audit file created by a server audit.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/sys-fn-get-audit-file-v2-transact-sql](https://learn.microsoft.com/en-us/sql/relational-databases/system-functions/sys-fn-get-audit-file-v2-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

The `sys.fn_get_audit_file_v2` system function is designed to retrieve audit log data with enhanced efficiency compared to its predecessor, `sys.fn_get_audit_file`. The function introduces time-based filtering at both the file and record levels, providing significant performance improvements, particularly for queries targeting specific time ranges.

Returns information from an audit file created by a server audit. For more information, see [SQL Server Audit (Database Engine)](https://learn.microsoft.com/en-us/sql/relational-databases/security/auditing/sql-server-audit-database-engine).

- For information on setting up Azure SQL Database auditing, see [Get Started with SQL Database auditing](https://learn.microsoft.com/en-us/azure/sql-database/sql-database-auditing?view=azuresql-db&preserve-view=true).
- For information on setting up Fabric Data Warehouse auditing, see [SQL Audit Logs in Fabric Data Warehouse](https://learn.microsoft.com/en-us/fabric/data-warehouse/sql-audit-logs).
- For information on setting up SQL database in Fabric auditing, see [SQL Audit in SQL database in Fabric](https://learn.microsoft.com/en-us/fabric/database/sql/auditing).

![](<../../../_media/topic_link_icon_370444.svg>) [Transact-SQL syntax conventions](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/transact-sql-syntax-conventions-transact-sql)

## Sections (read in order)

1. [Syntax + Arguments](<01_Syntax_Arguments.md>)
2. [Table returned](<02_Table_returned.md>)
3. [Improvements over sys.fn_get_audit_file](<03_Improvements_over_sys_fn_get_audit.md>)
4. [Permissions](<04_Permissions.md>)
5. [Examples](<05_Examples.md>)
6. [More information](<06_More_information.md>)
7. [Related content](<07_Related_content.md>)
