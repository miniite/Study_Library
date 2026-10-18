---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/merge/07_Incrementally_sync_Delta_Lake_tabl"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/delta/merge"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Upsert into a Delta Lake table using merge - Incrementally sync Delta Lake table with source

[← Data deduplication when writing into Delta Lake tables](<06_Data_deduplication_when_writing_in.md>) · [overview ↑](<_index.md>) · section 7/7 of [Upsert into a Delta Lake table using merge](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Upsert data into a Delta Lake table using merge on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/delta/merge](https://learn.microsoft.com/en-us/azure/databricks/delta/merge); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In Databricks SQL and Databricks Runtime 12.2 LTS and above, you can use `WHEN NOT MATCHED BY SOURCE` to create arbitrary conditions to atomically delete and replace a portion of a table. This can be especially useful when you have a source table where records may change or be deleted for several days after initial data entry, but eventually settle to a final state.

The following query shows using this pattern to select 5 days of records from the source, update matching records in the target, insert new records from the source to the target, and delete all unmatched records from the past 5 days in the target.

```sql
MERGE INTO target AS t
USING (SELECT * FROM source WHERE created_at >= (current_date() - INTERVAL '5' DAY)) AS s
ON t.key = s.key
WHEN MATCHED THEN UPDATE SET *
WHEN NOT MATCHED THEN INSERT *
WHEN NOT MATCHED BY SOURCE AND created_at >= (current_date() - INTERVAL '5' DAY) THEN DELETE
```

By providing the same boolean filter on the source and target tables, you are able to dynamically propagate changes from your source to target tables, including deletes.

Note

While this pattern can be used without any conditional clauses, this would lead to fully rewriting the target table which can be expensive.
