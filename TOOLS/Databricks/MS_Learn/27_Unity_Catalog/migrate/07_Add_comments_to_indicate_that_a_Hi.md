---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/migrate/07_Add_comments_to_indicate_that_a_Hi"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/migrate"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Upgrade Hive tables and views to Unity Catalog - Add comments to indicate that a Hive table has been migrated

[← Upgrade a Hive table to a Unity Catalog managed table using CREATE TABLE AS SELECT](<06_Upgrade_a_Hive_table_to_a_Unity_Ca.md>) · [overview ↑](<_index.md>) · section 7/7 of [Upgrade Hive tables and views to Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Learn how to upgrade tables and views in your Azure Databricks workspace-local Hive metastore to Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/migrate](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/migrate); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you add a comment to the deprecated Hive table that points users to the new Unity Catalog table, notebooks and SQL query editor queries that reference the deprecated Hive table will display the deprecated table name using strikethrough text, display the comment as a warning, and provide a **Quick Fix** link to Genie Code, which can update your code to reference the new table.

![Hive table deprecation warning](<../../_media/hive_migration_table_comment_238930_2b0b6f.png>)

Your comment must use the following format:

```
This table is deprecated. Please use catalog.default.table instead of hive_metastore.schema.table.
```

To learn how to add table comments using Catalog Explorer, see [Add comments to data and AI assets](<../../06_Data_guides/comments.md>). To learn how to add table comments using SQL statements in a notebook or the SQL query editor, see [COMMENT ON](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-comment).

## Use Genie Code to update a deprecated table reference

You can use Genie Code to replace references to deprecated Hive metastore tables with their Unity Catalog equivalents. Genie Code has advanced table search capabilities that can find the equivalent Unity Catalog table even if you don't know where in your catalog it is. Ask Genie Code to replace a `hive_metastore` table with an equivalent one in Unity Catalog, and it searches your catalog, identifies the best match based on schema similarity, and updates your code.

![Using Genie Code to replace a Hive metastore table with a UC equivalent.](<../../_media/hive_to_uc_sql_ca3971_25b480.gif>)

See also [Genie Code features and capabilities](<../../11_Genie/features_capabilities.md>).
