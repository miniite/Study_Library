---
id: "TOOLS/Databricks/MS_Learn/21_Tables/transactions/08_Use_transactions_from_different_cl"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/transactions/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transactions - Use transactions from different clients

[← Best practices](<07_Best_practices.md>) · [Limitations →](<09_Limitations.md>) · section 8/10 of [Transactions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/10)** - Run multiple SQL statements as a single atomic transaction on Unity Catalog tables on Azure Databricks. All changes succeed or roll back together, guaranteeing data consistency.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/transactions/](https://learn.microsoft.com/en-us/azure/databricks/transactions/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Transactions work across various client interfaces:

- **SQL Editor and notebooks**: Use [`BEGIN ATOMIC ... END;`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-txn-begin-atomic) or [`BEGIN TRANSACTION; ... COMMIT;`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-txn-begin) syntax directly in SQL cells or use `spark.sql()` in Python/Scala notebooks. See [Transaction modes](<../transaction_modes/_index.md>).
- **JDBC applications**: Use JDBC API methods (`setAutoCommit(false)`, `commit()`, `rollback()`) with the [Databricks JDBC driver](https://github.com/databricks/databricks-jdbc/releases) version 3.0.5 and above. See [Example: Use transactions](<../../23_Developers/example/_index.md>). For a list of unsupported JDBC operations within transactions, see [Unsupported JDBC operations](<../transaction_modes/_index.md>).
- **ODBC applications**: Use the [Databricks ODBC Driver](<../../23_Developers/odbc.md>) version 2.10.0 and above. For a list of unsupported ODBC operations within transactions, see [Unsupported ODBC operations](<../transaction_modes/_index.md>).
- **Python applications**: Use the Databricks SQL Connector with `autocommit=False`. See [Databricks SQL Connector for Python](<../../23_Developers/python_sql_connector/_index.md>). For a list of unsupported Python connector operations within transactions, see [Unsupported Python connector operations](<../transaction_modes/_index.md>).
- **Statement Execution API**: Run transactions using SQL syntax through API calls. See [Use with Statement Execution API](<../transaction_modes/_index.md>).
