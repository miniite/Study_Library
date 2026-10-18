---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/streaming_table_schema_evolution/03_Handle_an_incompatible_source_type"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/streaming-table-schema-evolution"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Update a streaming table schema with ALTER TABLE - Handle an incompatible source type change

[← Update your pipeline source code after the `ALTER`](<02_Update_your_pipeline_source_code_a.md>) · [Handle non-additive source schema changes →](<04_Handle_non_additive_source_schema.md>) · section 3/5 of [Update a streaming table schema with ALTER TABLE](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Use ALTER TABLE to add, drop, or rename columns and widen column types on a streaming table without a full refresh or a checkpoint reset.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/streaming-table-schema-evolution](https://learn.microsoft.com/en-us/azure/databricks/ldp/streaming-table-schema-evolution); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If a source changes a column type incompatibly, for example `user_id` from `STRING` to `INT`, the pipeline update fails because Delta cannot convert the existing column. Migrate the column in place instead of running a full refresh:

```sql
-- 1. Add a column with the new type.
ALTER TABLE main.bronze.users ADD COLUMN user_id_new INT;

-- 2. Backfill it from the old column.
UPDATE main.bronze.users SET user_id_new = CAST(user_id AS INT);

-- 3. Drop the old column.
ALTER TABLE main.bronze.users DROP COLUMN user_id;

-- 4. Rename the new column into place.
ALTER TABLE main.bronze.users RENAME COLUMN user_id_new TO user_id;
```

Then update the pipeline source code to declare `user_id` as `INT` and run an update. The update succeeds without a checkpoint reset or a full refresh.

Step 2 is a DML statement against a streaming table, which has its own requirements. See [Add, change, or delete data in a target streaming table](<../cdc_advanced/_index.md>). If a downstream query streams from this table, you may need to set [`skipChangeCommits`](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/delta-lake#skipChangeCommits) when reading it so the backfill does not fail that stream.
