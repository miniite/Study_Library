---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/feature_tables/01_Create_a_database_for_feature_tabl"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/workspace-feature-store/feature-tables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with feature tables in Workspace Feature Store (legacy) - Create a database for feature tables

[← overview](<_index.md>) · [Create a feature table in Databricks Feature Store →](<02_Create_a_feature_table_in_Databric.md>) · section 1/6 of [Work with feature tables in Workspace Feature Store (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn how to create and work with feature tables in the Workspace Feature Store in Databricks including how to update, control access, and browse feature tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/workspace-feature-store/feature-tables](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/workspace-feature-store/feature-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before creating any feature tables, you must create a [database](<../../06_Data_guides/schemas.md>) to store them.

```
%sql CREATE DATABASE IF NOT EXISTS <database-name>
```

Feature tables are stored as [Delta tables](<../../21_Tables/delta/_index.md>). When you create a feature table with `create_table` (Feature Store client v0.3.6 and above) or `create_feature_table` (v0.3.5 and below), you must specify the database name. For example, this argument creates a Delta table named `customer_features` in the database `recommender_system`.

`name='recommender_system.customer_features'`

When you publish a feature table to an online store, the default table and database name are the ones specified when you created the table; you can specify different names using the `publish_table` method.

The Databricks Feature Store UI shows the name of the table and database in the online store, along with other metadata.
