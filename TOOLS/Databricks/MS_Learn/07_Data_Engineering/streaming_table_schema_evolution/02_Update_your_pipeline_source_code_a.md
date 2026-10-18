---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/streaming_table_schema_evolution/02_Update_your_pipeline_source_code_a"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/streaming-table-schema-evolution"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Update a streaming table schema with ALTER TABLE - Update your pipeline source code after the `ALTER`

[← Supported operations](<01_Supported_operations.md>) · [Handle an incompatible source type change →](<03_Handle_an_incompatible_source_type.md>) · section 2/5 of [Update a streaming table schema with ALTER TABLE](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Use ALTER TABLE to add, drop, or rename columns and widen column types on a streaming table without a full refresh or a checkpoint reset.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/streaming-table-schema-evolution](https://learn.microsoft.com/en-us/azure/databricks/ldp/streaming-table-schema-evolution); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

`ALTER TABLE` changes the table. It does not change your pipeline source code. If your streaming table declares an explicit schema, you must make the same change in the pipeline source code, or the next pipeline update reconciles the table back toward the declared schema. This is the general behavior described in [Limitation: Pipeline updates and changes made with `ALTER`](<../using_alter_sql.md#limitation>).

For a streaming table with an implicit schema, such as `CREATE OR REFRESH STREAMING TABLE st AS SELECT * FROM ...`, no source code change is needed.

If the pipeline runs on a schedule, a triggered update could run between your `ALTER TABLE` and your source code change and reconcile the table back to the declared schema. To avoid this, pause the pipeline while you make the matching change:

1. Pause the pipeline schedule.
2. Run the `ALTER TABLE` statement.
3. Update the pipeline source code to match the new schema.
4. Unpause the pipeline schedule.
