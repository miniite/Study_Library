---
id: "TOOLS/Databricks/MS_Learn/21_Tables/transactions/09_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/transactions/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transactions - Limitations

[← Use transactions from different clients](<08_Use_transactions_from_different_cl.md>) · [Additional resources →](<10_Additional_resources.md>) · section 9/10 of [Transactions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/10)** - Run multiple SQL statements as a single atomic transaction on Unity Catalog tables on Azure Databricks. All changes succeed or roll back together, guaranteeing data consistency.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/transactions/](https://learn.microsoft.com/en-us/azure/databricks/transactions/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following limitations apply to transactions:

| Limitation | Description |
| --- | --- |
| Interactive transaction conflicts | Interactive transactions ([BEGIN TRANSACTION](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-txn-begin); ... [COMMIT](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-txn-commit);) use more conservative conflict detection than non-interactive transactions and can conflict at the table level, except for INSERT operations that do not read from the target table. Use non-interactive transactions ([ATOMIC compound statement](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-txn-begin-atomic)) when row-level conflict detection is important. See [Non-interactive transactions](<../transaction_modes/_index.md>). |
| Write targets | You can only write to Unity Catalog managed Delta or Iceberg tables that have the `catalogManaged` table feature enabled. See [Catalog commits](<../catalog_commits.md>). |
| DDL operations not supported | Run DDL operations, such as `CREATE TABLE`, `ALTER TABLE`, or `DROP TABLE`, outside of transactions. For the operations that transactions support, see [Supported operations](#supported-operations). |
| Some metadata operations not supported | Some metadata operations do not work inside transactions regardless of protocol. This includes Thrift RPC-based metadata calls (such as JDBC `DatabaseMetaData` methods and ODBC catalog functions), SQL-based commands that enumerate objects (such as `SHOW TABLES` and `SHOW DATABASES`), and `SELECT` queries against system tables. Run these metadata operations outside of transactions. |
| `COPY INTO` concurrency | A transaction running a `COPY INTO` command fails if another `COPY INTO` command runs concurrently to write to the same table and commits first. |
| Row-level concurrency for `MERGE` | Row-level concurrency for `MERGE` operations is not supported on AWS GovCloud or on single-user (dedicated) clusters. On these platforms, `MERGE` operations use table-level concurrency. See [Row-level concurrency](<../row_level_concurrency/_index.md>). |
| Table and view limits | A transaction can read from or write to up to 100 tables combined, and can read from up to 100 views. Each table can have up to 100 intermediate commits within a transaction. |
| Time travel not supported | You cannot use [time travel](<../history/_index.md>) within a transaction. |
| Idle timeout | Interactive transactions roll back after 10 minutes of inactivity. The transaction is terminated without side effects, but you must explicitly run [ROLLBACK](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-txn-rollback) to clear the transaction state if the session is still active. |
| Lineage | Transactions emit [lineage](<../../27_Unity_Catalog/data_lineage/_index.md>) as each read and write occurs. Lineage events persist even if the transaction is rolled back. |
| Maximum duration | All transactions automatically roll back after 48 hours total duration. For interactive transactions, the transaction is terminated without side effects, but you must explicitly run [ROLLBACK](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-txn-rollback) to clear the transaction state if the session is still active. |
| OpenSharing shared tables requirement | OpenSharing providers must [share a table `WITH HISTORY`](<../../10_Data_sharing/create_share/_index.md>) to allow recipients to run transactions on it. Recipients can run transactions using any type of compute. |
| OpenSharing recipient compute restrictions | Azure Databricks recipients can only run transactions on shared views, materialized views, streaming tables, and non-Iceberg foreign tables. Recipients in the same Azure Databricks account as their provider must use shared or serverless compute. Recipients in a different account must use serverless compute. |
| OpenSharing source table conflict | OpenSharing recipients cannot reference a shared view and a shared table that reference the same source table within a single transaction. |
