---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/teradata/04_ANSI_compliance"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/teradata"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run federated queries on Teradata - ANSI compliance

[← Create a foreign catalog](<03_Create_a_foreign_catalog.md>) · [Supported pushdowns →](<05_Supported_pushdowns.md>) · section 4/5 of [Run federated queries on Teradata](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to configure Azure Databricks Lakehouse Federation to run federated queries on Teradata data that is not managed by Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/teradata](https://learn.microsoft.com/en-us/azure/databricks/query-federation/teradata); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Teradata connector uses `TMODE=ANSI` by default for all sessions starting in Databricks Runtime 17.1. This setting aligns string comparison and numeric operations behavior with the ANSI SQL dialect that Azure Databricks uses by default. In `ANSI` mode, string comparisons are case-sensitive, whereas in Teradata's legacy `TERA` mode they are case-insensitive (for example, `'ABC' = 'abc'` evaluates to true). The legacy behavior might produce unexpected results when you query Teradata from ANSI-enabled Azure Databricks compute.

Important

If you switch to Databricks Runtime 17.1 or later, Databricks SQL, or Serverless compute, the default session mode changes from `TERA` to `ANSI`. This might affect query results, especially for Teradata views that rely on case-insensitive string matching. For example, a view with a filter like `WHERE status = 'Active'` might return different results if the underlying data contains `'ACTIVE'` or `'active'` because `ANSI` mode treats those as different values.
