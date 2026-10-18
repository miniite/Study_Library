---
id: "TOOLS/Databricks/MS_Learn/21_Tables/transactions/06_Error_handling_and_rollback"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/transactions/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transactions - Error handling and rollback

[← Transaction isolation](<05_Transaction_isolation.md>) · [Best practices →](<07_Best_practices.md>) · section 6/10 of [Transactions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/10)** - Run multiple SQL statements as a single atomic transaction on Unity Catalog tables on Azure Databricks. All changes succeed or roll back together, guaranteeing data consistency.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/transactions/](https://learn.microsoft.com/en-us/azure/databricks/transactions/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table describes how error rollbacks occur for both transaction types:

| Scenario | Behavior for non-interactive transactions | Behavior for interactive transactions |
| --- | --- | --- |
| Statement failure | Any statement that raises an error causes immediate automatic rollback. | You must explicitly run [ROLLBACK](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-txn-rollback) to discard changes if the session is still active. |
| Failed validation logic or business rules | Use [`SIGNAL`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/control-flow/signal-stmt) to throw an exception and trigger automatic rollback. | Run [ROLLBACK](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-txn-rollback) to discard changes. |
| Session disconnect | The transaction automatically rolls back. | The transaction automatically rolls back. |
| Timeout | Automatically rolls back after 48 hours total duration. | Automatically rolls back after 10 minutes of inactivity or 48 hours total duration (see [Limitations](#limitations)). The transaction is terminated without side effects, but you must explicitly run [ROLLBACK](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-txn-rollback) to clear the transaction state if the session is still active. |

For interactive transactions, you can explicitly roll back using the [ROLLBACK](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-txn-rollback) statement. This allows you to discard changes based on validation logic or business rules, or after a statement failure when the session remains active.
