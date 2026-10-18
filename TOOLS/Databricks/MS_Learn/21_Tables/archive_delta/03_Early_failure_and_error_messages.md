---
id: "TOOLS/Databricks/MS_Learn/21_Tables/archive_delta/03_Early_failure_and_error_messages"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/optimizations/archive-delta"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Archival support in Azure Databricks - Early failure and error messages

[← Why should you enable archival support?](<02_Why_should_you_enable_archival_sup.md>) · [Enable archival support →](<04_Enable_archival_support.md>) · section 3/7 of [Archival support in Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Archival support in Azure Databricks keeps Delta Lake table queries working when cloud lifecycle policies move older files to archival storage tiers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/optimizations/archive-delta](https://learn.microsoft.com/en-us/azure/databricks/optimizations/archive-delta); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For queries that must scan archived files to generate correct results, configuring archival support for Delta Lake has these effects:

- Queries fail early if they attempt to access archived files, reducing wasted compute and allowing users to adapt and re-run queries quickly.
- Error messages inform users that a query has failed because the query attempted to access archived files.

Users can generate a report of files that must be restored using the `SHOW ARCHIVED FILES` syntax. See [Show archived files](#show).

Important

If you get the error `Not enough files to satisfy LIMIT`, your table does not have enough data rows in unarchived files to satisfy the number of records specified by `LIMIT`. Lower the `LIMIT` clause to find enough unarchived rows to meet the specified `LIMIT`. See [Limitations](#limitations).
