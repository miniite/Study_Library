---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/streaming_table_schema_evolution"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/streaming-table-schema-evolution"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Update a streaming table schema with ALTER TABLE

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/streaming-table-schema-evolution)

<!-- explainer:start -->
> **From Microsoft Learn** - Use ALTER TABLE to add, drop, or rename columns and widen column types on a streaming table without a full refresh or a checkpoint reset.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/streaming-table-schema-evolution](https://learn.microsoft.com/en-us/azure/databricks/ldp/streaming-table-schema-evolution); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Updating a streaming table schema with `ALTER TABLE` is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To request access, [sign up for the Beta](https://forms.cloud.microsoft/r/qdkTQnxdxN).

`ALTER TABLE` supports column-level schema changes: adding, dropping, and renaming columns, and widening a column's type. These are metadata-only operations. They do not require a full refresh, do not reset the streaming checkpoint, and do not re-ingest data.

Note

Auto Loader tracks its own source schema, so `DROP COLUMN` and `RENAME COLUMN` might not fully take effect on tables backed by Auto Loader. See [Auto Loader source schemas are not updated](#auto-loader-sources).

## Sections (read in order)

1. [Supported operations](<01_Supported_operations.md>)
2. [Update your pipeline source code after the `ALTER`](<02_Update_your_pipeline_source_code_a.md>)
3. [Handle an incompatible source type change](<03_Handle_an_incompatible_source_type.md>)
4. [Handle non-additive source schema changes](<04_Handle_non_additive_source_schema.md>)
5. [Limitations](<05_Limitations.md>)
