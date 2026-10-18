---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/expectation_patterns/05_Schema_evolution_pattern"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/expectation-patterns"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Expectation recommendations and advanced patterns - Schema evolution pattern

[← Missing record detection](<04_Missing_record_detection.md>) · [Range-based validation pattern →](<06_Range_based_validation_pattern.md>) · section 5/7 of [Expectation recommendations and advanced patterns](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Advanced expectation patterns in Lakeflow pipelines: reusable rules, row count and primary key checks, schema evolution, and quarantining invalid records.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/expectation-patterns](https://learn.microsoft.com/en-us/azure/databricks/ldp/expectation-patterns); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following example shows how to handle schema evolution for additional columns. Use this pattern when you're migrating data sources or handling multiple versions of upstream data, ensuring backward compatibility while enforcing data quality:

![LFP schema evolution validation with expectations usage](<../../_media/schema_validation_graph_ce6b9f_a73f94.png>)

### Python

```python
@dp.table
@dp.expect_all_or_fail({
  "required_columns": "col1 IS NOT NULL AND col2 IS NOT NULL",
  "valid_col3": "CASE WHEN col3 IS NOT NULL THEN col3 > 0 ELSE TRUE END"
})
def evolving_table():
  # Legacy data (V1 schema)
  legacy_data = spark.read.table("legacy_source")

  # New data (V2 schema)
  new_data = spark.read.table("new_source")

  # Combine both sources
  return legacy_data.unionByName(new_data, allowMissingColumns=True)
```

### SQL

```sql
CREATE OR REFRESH MATERIALIZED VIEW evolving_table(
  -- Merging multiple constraints into one as expect_all is Python-specific API
  CONSTRAINT valid_migrated_data EXPECT (
    (col1 IS NOT NULL AND col2 IS NOT NULL) AND (CASE WHEN col3 IS NOT NULL THEN col3 > 0 ELSE TRUE END)
  ) ON VIOLATION FAIL UPDATE
) AS
  SELECT * FROM new_source
  UNION
  SELECT *, NULL as col3 FROM legacy_source;
```
