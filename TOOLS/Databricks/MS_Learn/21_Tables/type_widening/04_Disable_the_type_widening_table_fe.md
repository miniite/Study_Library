---
id: "TOOLS/Databricks/MS_Learn/21_Tables/type_widening/04_Disable_the_type_widening_table_fe"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/features/type-widening"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Type widening - Disable the type widening table feature

[← Auto Loader](<03_Auto_Loader.md>) · [Streaming from a Delta Lake table →](<05_Streaming_from_a_Delta_Lake_table.md>) · section 4/8 of [Type widening](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Delta Lake type widening on Azure Databricks allows you to change column data types to a wider type without rewriting data files, supporting manual and schema-evolution-driven type changes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/features/type-widening](https://learn.microsoft.com/en-us/azure/databricks/tables/features/type-widening); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can prevent accidental type widening on enabled tables by setting the property to `false`:

```sql
  ALTER TABLE <table_name> SET TBLPROPERTIES ('delta.enableTypeWidening' = 'false')
```

This setting prevents future type changes to the table, but doesn't remove the type widening table feature or undo previous type changes.

If you need to completely remove the type widening table features, you can use the `DROP FEATURE` command as shown in the following example:

```sql
 ALTER TABLE <table-name> DROP FEATURE 'typeWidening' [TRUNCATE HISTORY]
```

Note

Tables that enabled type widening using Databricks Runtime 15.4 LTS require you to drop the feature `typeWidening-preview` instead.

When dropping type widening, Databricks rewrites all data files that don't conform to the current table schema. See [Drop a Delta Lake table feature and downgrade table protocol](<../drop_feature.md>).
