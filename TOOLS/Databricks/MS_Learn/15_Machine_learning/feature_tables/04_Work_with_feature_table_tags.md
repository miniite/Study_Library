---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/feature_tables/04_Work_with_feature_table_tags"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/workspace-feature-store/feature-tables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with feature tables in Workspace Feature Store (legacy) - Work with feature table tags

[← Update a feature table](<03_Update_a_feature_table.md>) · [Update data sources for a feature table →](<05_Update_data_sources_for_a_feature.md>) · section 4/6 of [Work with feature tables in Workspace Feature Store (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn how to create and work with feature tables in the Workspace Feature Store in Databricks including how to update, control access, and browse feature tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/workspace-feature-store/feature-tables](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/workspace-feature-store/feature-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Tags are key-value pairs that you can create and use to [search for feature tables](#search-and-browse-feature-tables). You can create, edit, and delete tags using the Feature Store UI or the [Feature Store Python API](<../python_api.md>).

### Work with feature table tags in the UI

Use the Feature Store UI to search for or browse feature tables. To access the UI, in the sidebar, under **AI/ML**, click **Features**.

#### Add a tag using the Feature Store UI

1. Click ![Tag icon](<../../_media/tags_ad9deb_cd62a4.png>) if it is not already open. The tags table appears.

   ![tag table](<../../_media/tags_open_f35860_627427.png>)
2. Click in the **Name** and **Value** fields and enter the key and value for your tag.
3. Click **Add**.

#### Edit or delete a tag using the Feature Store UI

To edit or delete an existing tag, use the icons in the **Actions** column.

![tag actions](<../../_media/tag_edit_or_delete_3720b1_28d5b1.png>)

### Work with feature table tags using the Feature Store Python API

On clusters running v0.4.1 and above, you can create, edit, and delete tags using the [Feature Store Python API](<../python_api.md>).

#### Requirements

Feature Store client v0.4.1 and above

#### Create feature table with tag using the Feature Store Python API

```python
from databricks.feature_store import FeatureStoreClient
fs = FeatureStoreClient()

customer_feature_table = fs.create_table(
  ...
  tags={"tag_key_1": "tag_value_1", "tag_key_2": "tag_value_2", ...},
  ...
)
```

#### Add, update, and delete tags using the Feature Store Python API

```python
from databricks.feature_store import FeatureStoreClient
fs = FeatureStoreClient()

# Upsert a tag
fs.set_feature_table_tag(table_name="my_table", key="quality", value="gold")

# Delete a tag
fs.delete_feature_table_tag(table_name="my_table", key="quality")
```
