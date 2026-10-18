---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/streaming_table_schema_evolution/04_Handle_non_additive_source_schema"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/streaming-table-schema-evolution"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Update a streaming table schema with ALTER TABLE - Handle non-additive source schema changes

[← Handle an incompatible source type change](<03_Handle_an_incompatible_source_type.md>) · [Limitations →](<05_Limitations.md>) · section 4/5 of [Update a streaming table schema with ALTER TABLE](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Use ALTER TABLE to add, drop, or rename columns and widen column types on a streaming table without a full refresh or a checkpoint reset.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/streaming-table-schema-evolution](https://learn.microsoft.com/en-us/azure/databricks/ldp/streaming-table-schema-evolution); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When a source read by your streaming table drops or renames a column, the stream stops and reports the change instead of guessing your intent. Acknowledge the change to continue:

```json
{
  "configuration": {
    "spark.databricks.delta.streaming.allowSourceColumnDrop": "always",
    "spark.databricks.delta.streaming.allowSourceColumnRename": "always"
  }
}
```

Set each configuration to `always` or to a specific Delta table version:

- `always` acknowledges all current and future changes of that kind for the pipeline.
- A version number acknowledges all schema changes up to and including that version of the source table. Find the version in the source table's history with `DESCRIBE HISTORY`, or from the error reported when the stream stops.

Note

Acknowledging a source change does not propagate it to the streaming table. Use `ALTER TABLE` to make the matching change on the target.
