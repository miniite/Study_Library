---
id: "TOOLS/Databricks/MS_Learn/21_Tables/transactions/03_Supported_operations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/transactions/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transactions - Supported operations

[← Transaction modes](<02_Transaction_modes.md>) · [Read from non-transactional sources →](<04_Read_from_non_transactional_source.md>) · section 3/10 of [Transactions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/10)** - Run multiple SQL statements as a single atomic transaction on Unity Catalog tables on Azure Databricks. All changes succeed or roll back together, guaranteeing data consistency.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/transactions/](https://learn.microsoft.com/en-us/azure/databricks/transactions/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use the following operations within transactions:

| Operation | Description |
| --- | --- |
| [`SELECT` (subselect)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-qry-select) | Query data and validate results |
| [`VALUES` clause](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-qry-select-values) | Generate test data or constant values |
| [`INSERT`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-dml-insert-into) (including all variants) | Add new rows |
| [`UPDATE`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/delta-update) | Modify existing rows |
| [`COPY INTO`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/delta-copy-into) | Load data from a file into a Delta table |
| [`DELETE FROM`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/delta-delete-from) | Remove rows |
| [`MERGE INTO`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/delta-merge-into) | Upsert patterns combining insert, update, and delete |
| [USE CATALOG](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-use-catalog) and [USE SCHEMA](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-use-schema) | Set the current catalog or schema for statements in the transaction |
| [EXECUTE IMMEDIATE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-execute-immediate) | Run a SQL statement that you construct dynamically at run time |
| [DESCRIBE TABLE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-describe-table) | Return metadata about a table, such as its columns and properties |
| [SHOW COLUMNS](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-show-columns) | List the columns in a table |
| [GET DIAGNOSTICS statement](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/control-flow/get-diagnostics-stmt) | Retrieve diagnostic information, such as the active-transaction state or the number of rows affected by the most recent statement |

## Supported read sources and write sinks

Transactions allow you to read from Unity Catalog tables (Delta Lake and Iceberg), streaming tables, views, and materialized views.

Delta Lake and Iceberg tables (including streaming tables) provide ACID guarantees, so they're supported in transactions as both read sources and write sinks. To read from non-transactional sources, use the `allow_nontransactional_read` hint. See [Read from non-transactional sources](#nontransactional-sources) and [Example: non-transactional read](#example-nontransactional-hint).
