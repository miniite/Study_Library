---
id: "TOOLS/Databricks/MS_Learn/21_Tables/type_widening/06_Lakeflow_pipelines"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/features/type-widening"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Type widening - Lakeflow pipelines

[← Streaming from a Delta Lake table](<05_Streaming_from_a_Delta_Lake_table.md>) · [OpenSharing →](<07_OpenSharing.md>) · section 6/8 of [Type widening](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Delta Lake type widening on Azure Databricks allows you to change column data types to a wider type without rewriting data files, supporting manual and schema-evolution-driven type changes.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/features/type-widening](https://learn.microsoft.com/en-us/azure/databricks/tables/features/type-widening); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can enable type widening for Lakeflow pipelines at the pipeline level or for individual tables. Type widening allows column types to be automatically widened during pipeline execution without requiring a full refresh of streaming tables. Type changes in materialized views always trigger a full recompute, and when a type change is applied to a source table, materialized views that depend on that table require a full recompute to reflect the new types.

### Enable type widening for an entire pipeline

To enable type widening for all tables in a pipeline, set the pipeline configuration `pipelines.enableTypeWidening`:

#### JSON

```json
{
  "configuration": {
    "pipelines.enableTypeWidening": "true"
  }
}
```

#### YAML

```yaml
configuration:
  pipelines.enableTypeWidening: 'true'
```

### Enable type widening for specific tables

You can also enable type widening for individual tables by setting the table property `delta.enableTypeWidening`:

#### Python

```python
import dlt

@dlt.table(
  table_properties={"delta.enableTypeWidening": "true"}
)
def my_table():
  return spark.readStream.table("source_table")
```

#### SQL

```sql
CREATE OR REFRESH STREAMING TABLE my_table
TBLPROPERTIES ('delta.enableTypeWidening' = 'true')
AS SELECT * FROM source_table
```

### Compatibility with downstream readers

Tables with type widening enabled can only be read in Databricks Runtime 15.4 LTS and above. If you want a table with type widening enabled in your pipeline to be readable by readers on Databricks Runtime 14.3 and below, you must either:

- Turn off type widening by removing the property `delta.enableTypeWidening`/`pipelines.enableTypeWidening` or setting it to false, and trigger a full refresh of the table.
- Enable [Compatibility Mode](<../../06_Data_guides/compatibility_mode/_index.md>) on your table.
