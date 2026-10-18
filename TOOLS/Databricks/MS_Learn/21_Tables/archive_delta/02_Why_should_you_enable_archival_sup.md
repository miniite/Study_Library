---
id: "TOOLS/Databricks/MS_Learn/21_Tables/archive_delta/02_Why_should_you_enable_archival_sup"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/optimizations/archive-delta"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Archival support in Azure Databricks - Why should you enable archival support?

[← When to use archival support](<01_When_to_use_archival_support.md>) · [Early failure and error messages →](<03_Early_failure_and_error_messages.md>) · section 2/7 of [Archival support in Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Archival support in Azure Databricks keeps Delta Lake table queries working when cloud lifecycle policies move older files to archival storage tiers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/optimizations/archive-delta](https://learn.microsoft.com/en-us/azure/databricks/optimizations/archive-delta); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Archival support allows only queries that return correct results without touching archived files. These queries include those that either:

- Query metadata only.
- Have filters that do not require scanning any archived files.

All queries that require data in archived files fail.

Important

Azure Databricks never returns results for queries that require archived files to return the correct result.

Enabling archival support for a table in Azure Databricks does not create or alter lifecycle policies defined for your cloud object storage. See [Change the lifecycle management transition rule](#change-rule).

Without archival support, operations against Delta Lake tables might break because data files or transaction log files have moved to archived locations and are unavailable when queried. Archival support introduces optimizations to avoid querying archived data when possible. It also adds new syntax to identify files that must be restored from archival storage to complete queries.

## Queries optimized for archived data

Archival support in Azure Databricks optimizes these queries against Delta Lake tables.

| Query | New behavior |
| --- | --- |
| `SELECT * FROM <table_name> LIMIT <limit> [WHERE <partition_predicate>]` | Automatically ignore archived files and return results from data in a non-archived storage tier. |
| Delta Lake maintenance commands: `OPTIMIZE`, `ZORDER`, `ANALYZE`, `PURGE` | Automatically ignore archived files and run maintenance on the rest of the table. |
| DDL and DML statements that overwrite data or delete data, including `REPLACE TABLE`, `INSERT OVERWRITE`, `TRUNCATE TABLE`, and `DROP TABLE` | Mark transaction log entries for target archived data files as deleted. |
| `FSCK REPAIR TABLE` | Ignore archived files and only check for files that haven't reached lifecycle policy. |
