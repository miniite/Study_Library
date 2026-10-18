---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/streaming_table_schema_evolution/05_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/streaming-table-schema-evolution"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Update a streaming table schema with ALTER TABLE - Limitations

[← Handle non-additive source schema changes](<04_Handle_non_additive_source_schema.md>) · [overview ↑](<_index.md>) · section 5/5 of [Update a streaming table schema with ALTER TABLE](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Use ALTER TABLE to add, drop, or rename columns and widen column types on a streaming table without a full refresh or a checkpoint reset.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/streaming-table-schema-evolution](https://learn.microsoft.com/en-us/azure/databricks/ldp/streaming-table-schema-evolution); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following limitations apply when you update a streaming table schema with `ALTER TABLE`.

- A full refresh regenerates the streaming table from the pipeline source code, so column changes made with `ALTER TABLE` are not preserved. Make the equivalent change in the pipeline source code if you need it to survive a full refresh.
- Auto Loader tracks its source schema independently of the streaming table. To make a `DROP COLUMN` or `RENAME COLUMN` take effect on a table backed by Auto Loader, see [Auto Loader source schemas are not updated](#auto-loader-sources).
- Streaming views are not supported. Schema evolution does not work when a streaming view sits on the path to the streaming table, covering both flows that read from a streaming view and flows defined from one. Use `ALTER TABLE` column operations only on streaming tables whose flows read directly from their sources.
- `DROP COLUMN` and `RENAME COLUMN` are blocked on streaming tables with an `AUTO CDC` flow, which tracks change data state keyed on column identifiers. The command fails with an error. `ADD COLUMN` and `ALTER COLUMN ... TYPE` are supported.
- Only top-level columns are supported. Changes to fields nested inside structs, arrays, or maps are not.

### Auto Loader source schemas are not updated

If a flow reads with Auto Loader, Auto Loader tracks the schema of its source files separately from the streaming table schema, and `ALTER TABLE` does not change it. For a source that keeps producing the column:

- `DROP COLUMN`: Auto Loader continues to infer the column from source files, and the next update writes it back to the table.
- `RENAME COLUMN`: Auto Loader keeps producing the old column name. For an implicit-schema table, the old column is added back alongside the new one.

To make a drop or rename take effect on a streaming table backed by Auto Loader, also constrain what Auto Loader reads. Declare an explicit reader schema that omits the column, and set the `rescuedDataColumn` option so the omitted field lands in the rescued data column rather than being dropped. When you supply a schema, Auto Loader does not add a rescued data column for you, so without that option the field is discarded. See [What is the rescued data column?](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/schema#rescue).

## Additional resources

- [ALTER TABLE ... COLUMN clause](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-alter-table-manage-column)
- [ALTER STREAMING TABLE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-alter-streaming-table)
- [Use `ALTER` statements with pipeline datasets](<../using_alter_sql.md>)
- [CREATE STREAMING TABLE (pipelines)](<../ldp_sql_ref_create_streaming_table/_index.md>)
- [Schema evolution in Azure Databricks](<../schema_evolution/_index.md>)
