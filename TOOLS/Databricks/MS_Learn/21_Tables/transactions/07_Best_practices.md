---
id: "TOOLS/Databricks/MS_Learn/21_Tables/transactions/07_Best_practices"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/transactions/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transactions - Best practices

[← Error handling and rollback](<06_Error_handling_and_rollback.md>) · [Use transactions from different clients →](<08_Use_transactions_from_different_cl.md>) · section 7/10 of [Transactions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/10)** - Run multiple SQL statements as a single atomic transaction on Unity Catalog tables on Azure Databricks. All changes succeed or roll back together, guaranteeing data consistency.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/transactions/](https://learn.microsoft.com/en-us/azure/databricks/transactions/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Follow these practices to reduce conflicts and optimize transaction performance.

### Avoid conflicts

- **Keep transactions short**: Long-running transactions increase conflict likelihood and hold resources longer.
- **Validate early**: Check preconditions at the beginning of a transaction to fail fast.
- **Use `BEGIN ATOMIC` for row-level concurrency**: Non-interactive transactions (`BEGIN ATOMIC ... END;`) detect conflicts at the row level, which reduces conflicts compared to the table-level detection that interactive transactions use. See [Non-interactive transactions](<../transaction_modes/_index.md>).
- **Build retry logic**: A transaction can fail at any time because of a conflict. Build retry logic into your application and retry failed transactions with fresh data.
- **Start each interactive session with a rollback**: Run [ROLLBACK](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-txn-rollback) at the start of an interactive session to clear any preexisting transaction state.
