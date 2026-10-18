---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/feature_tables_uc/04_Use_a_streaming_table_or_materiali"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/uc/feature-tables-uc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Feature tables in Unity Catalog - Use a streaming table or materialized view created by Lakeflow pipelines as a feature table

[← Use an existing Delta table in Unity Catalog as a feature table](<03_Use_an_existing_Delta_table_in_Uni.md>) · [Use an existing view in Unity Catalog as a feature table →](<05_Use_an_existing_view_in_Unity_Cata.md>) · section 4/8 of [Feature tables in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Create and work with feature tables in Unity Catalog. Update, browse, and govern feature tables using Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/uc/feature-tables-uc](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/uc/feature-tables-uc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Any streaming table or materialized view in Unity Catalog with a primary key can be a feature table in Unity Catalog, and you can use the Features UI and API with the table.

Note

- Lakeflow pipelines support for table constraints is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). The following code examples must be run using the Lakeflow pipelines [preview channel](https://learn.microsoft.com/en-us/azure/databricks/release-notes/dlt/#runtime-channels).
- Only the table owner can declare primary key constraints. The owner's name is displayed on the table detail page of Catalog Explorer.
- Verify that Feature Engineering in Unity Catalog supports the data type in the Delta table. See [Supported data types](<../feature_store/03_Supported_data_types.md#supported-data-types>).

To set primary keys for an existing streaming table or materialized view, update the schema of the streaming table or materialized view in the notebook that manages the object. Then, [refresh the table](<../../07_Data_Engineering/updates/_index.md>) to update the Unity Catalog object.

The following is the syntax to add a primary key to a materialized view:

### Databricks SQL

```sql
CREATE OR REFRESH MATERIALIZED VIEW existing_live_table(
  id int NOT NULL PRIMARY KEY,
  ...
) AS SELECT ...
```

### Python

```python
from pyspark import pipelines as dp

@dp.materialized_view(
  schema="""
    id int NOT NULL PRIMARY KEY,
    ...
    """
)
def existing_live_table():
  return ...
```
