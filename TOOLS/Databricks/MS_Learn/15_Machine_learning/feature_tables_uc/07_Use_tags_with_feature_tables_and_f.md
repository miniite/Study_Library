---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/feature_tables_uc/07_Use_tags_with_feature_tables_and_f"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/uc/feature-tables-uc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Feature tables in Unity Catalog - Use tags with feature tables and features in Unity Catalog

[← Update a feature table in Unity Catalog](<06_Update_a_feature_table_in_Unity_Ca.md>) · [Delete a feature table in Unity Catalog →](<08_Delete_a_feature_table_in_Unity_Ca.md>) · section 7/8 of [Feature tables in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Create and work with feature tables in Unity Catalog. Update, browse, and govern feature tables using Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/uc/feature-tables-uc](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/uc/feature-tables-uc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use tags, which are simple key-value pairs, to categorize and manage your feature tables and features.

For feature tables, you can create, edit, and delete tags using Catalog Explorer, SQL statements in a notebook or SQL query editor, or the Feature Engineering Python API.

For features, you can create, edit, and delete tags using Catalog Explorer or SQL statements in a notebook or SQL query editor.

See [Apply tags to Unity Catalog securable objects](<../../06_Data_guides/tags/_index.md>) and [Feature Engineering Python API](<../python_api.md>).

The following example shows how to use the Feature Engineering Python API to create, update, and delete feature table tags.

```python
from databricks.feature_engineering import FeatureEngineeringClient
fe = FeatureEngineeringClient()

# Create feature table with tags
customer_feature_table = fe.create_table(
  # ...
  tags={"tag_key_1": "tag_value_1", "tag_key_2": "tag_value_2", ...},
  # ...
)

# Upsert a tag
fe.set_feature_table_tag(name="customer_feature_table", key="tag_key_1", value="new_key_value")

# Delete a tag
fe.delete_feature_table_tag(name="customer_feature_table", key="tag_key_2")
```
