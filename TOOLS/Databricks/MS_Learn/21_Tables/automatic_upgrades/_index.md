---
id: "TOOLS/Databricks/MS_Learn/21_Tables/automatic_upgrades"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/automatic-upgrades"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automatic upgrades

**Learn page, split into 5 sections** · `feature-guide` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/tables/automatic-upgrades)

<!-- explainer:start -->
> **From Microsoft Learn** - Automatic upgrades enable recommended features on Unity Catalog managed Delta Lake and Apache Iceberg tables without code changes or manual `ALTER TABLE` statements, after verifying workload compatibility over an observation window.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/automatic-upgrades](https://learn.microsoft.com/en-us/azure/databricks/tables/automatic-upgrades); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks automatically upgrades Unity Catalog managed tables to use recommended features that are generally available, without requiring code changes or manual `ALTER TABLE` statements. Automatic upgrades verify that clients are compatible before turning on new features.

Automatic upgrades provide the following benefits:

- Reduce the administrative effort necessary to validate individual compatibility requirements for each table and feature combination in your workspaces. This is especially helpful if you have catalogs with thousands of tables.
- Automatically gain the latest performance and reliability improvements on your managed tables.
- Upgrade tables safely. Automatic upgrades only turn on features after verifying workload compatibility.

For more details on the benefits associated with these features, see [Automatic Upgrades: best practice features for your lakehouse tables](https://www.databricks.com/blog/automatic-upgrades-best-practice-features-your-lakehouse-tables).

## Sections (read in order)

1. [How automatic upgrades work](<01_How_automatic_upgrades_work.md>)
2. [Supported features](<02_Supported_features.md>)
3. [Observe enabled features](<03_Observe_enabled_features.md>)
4. [Limitations](<04_Limitations.md>)
5. [Frequently asked questions](<05_Frequently_asked_questions.md>)
