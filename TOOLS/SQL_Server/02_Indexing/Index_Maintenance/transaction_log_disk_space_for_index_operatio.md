---
id: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance/transaction_log_disk_space_for_index_operatio"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Index_Maintenance"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/indexes/transaction-log-disk-space-for-index-operations"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transaction log disk space for index operations

**Learn page** · `best-practice` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/transaction-log-disk-space-for-index-operations)

<!-- explainer:start -->
> **From Microsoft Learn** - Transaction Log Disk Space for Index Operations
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/indexes/transaction-log-disk-space-for-index-operations](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/transaction-log-disk-space-for-index-operations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Applies to:** ![](<../../_media/yes_icon_81c697.svg>) [SQL Server](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Database](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [Azure SQL Managed Instance](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to) ![](<../../_media/yes_icon_81c697.svg>) [SQL database in](https://learn.microsoft.com/en-us/sql/sql-server/sql-docs-navigation-guide#applies-to)

Large-scale index operations can generate large data loads that can cause the transaction log to fill quickly. To make sure that the index operation can be rolled back, the transaction log can't be truncated until the index operation has completed; however, the log can be backed up during the index operation. Therefore, the transaction log must have sufficient room to store both the index operation transactions and any concurrent user transactions for the duration of the index operation.

This is true for both offline and online index operations. Because the underlying tables can't be accessed during an offline index operation, there might be few user transactions and the log might not grow as quickly. Online index operations don't prevent concurrent user activity, therefore, large-scale online index operations combined with significant concurrent user transactions can cause continuous growth of the transaction log without an option to truncate the log.

## Recommendations

When you run large-scale index operations, consider the following recommendations:

1. Make sure the transaction log is backed up and truncated before running large-scale index operations online, and that the log has sufficient space to store the projected index and user transactions.

1. Consider setting the `SORT_IN_TEMPDB` option to `ON` for the index operation. This separates the index transactions from the concurrent user transactions. The index transactions are stored in the `tempdb` transaction log, and the concurrent user transactions are stored in the transaction log of the user database. This allows for the transaction log of the user database to be truncated during the index operation if necessary. Additionally, if the `tempdb` log isn't on the same disk as the user database log, the two logs aren't competing for the same disk space.

   > **Note**
   > Verify that the `tempdb` database and transaction log have sufficient disk space to handle the index operation. The `tempdb` transaction log can't be truncated until the index operation is completed.

1. Use a database recovery model that allows for minimal logging of the index operation. This might reduce the size of the log and prevent the log from filling the log space.

1. Don't run the online index operation in an explicit transaction. The log isn't truncated until the explicit transaction ends.

## Related content

- [Disk space requirements for index DDL operations](<disk_space_requirements_for_index_ddl_operati.md>)
- [Index disk space example](<index_disk_space_example.md>)
