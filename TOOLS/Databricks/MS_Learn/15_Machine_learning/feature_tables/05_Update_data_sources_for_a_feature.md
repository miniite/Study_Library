---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/feature_tables/05_Update_data_sources_for_a_feature"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/workspace-feature-store/feature-tables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with feature tables in Workspace Feature Store (legacy) - Update data sources for a feature table

[← Work with feature table tags](<04_Work_with_feature_table_tags.md>) · [Delete a feature table →](<06_Delete_a_feature_table.md>) · section 5/6 of [Work with feature tables in Workspace Feature Store (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn how to create and work with feature tables in the Workspace Feature Store in Databricks including how to update, control access, and browse feature tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/workspace-feature-store/feature-tables](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/workspace-feature-store/feature-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Feature store automatically tracks the data sources used to compute features. You can also manually update the data sources by using the [Feature Store Python API](<../python_api.md>).

### Requirements

Feature Store client v0.5.0 and above

### Add data sources using the Feature Store Python API

Below are some example commands. For details, see [the API documentation](<../python_api.md>).

```python
from databricks.feature_store import FeatureStoreClient
fs = FeatureStoreClient()

# Use `source_type="table"` to add a table in the metastore as data source.
fs.add_data_sources(feature_table_name="clicks", data_sources="user_info.clicks", source_type="table")

# Use `source_type="path"` to add a data source in path format.
fs.add_data_sources(feature_table_name="user_metrics", data_sources="dbfs:/FileStore/user_metrics.json", source_type="path")

# Use `source_type="custom"` if the source is not a table or a path.
fs.add_data_sources(feature_table_name="user_metrics", data_sources="user_metrics.txt", source_type="custom")
```

### Delete data sources using the Feature Store Python API

For details, see [the API documentation](<../python_api.md>).

Note

The following command deletes data sources of all types (“table”, “path”, and “custom”) that match the source names.

```python
from databricks.feature_store import FeatureStoreClient
fs = FeatureStoreClient()
fs.delete_data_sources(feature_table_name="clicks", sources_names="user_info.clicks")
```
