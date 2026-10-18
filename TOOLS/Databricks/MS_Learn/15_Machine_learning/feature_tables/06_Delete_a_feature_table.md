---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/feature_tables/06_Delete_a_feature_table"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/workspace-feature-store/feature-tables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with feature tables in Workspace Feature Store (legacy) - Delete a feature table

[← Update data sources for a feature table](<05_Update_data_sources_for_a_feature.md>) · [overview ↑](<_index.md>) · section 6/6 of [Work with feature tables in Workspace Feature Store (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn how to create and work with feature tables in the Workspace Feature Store in Databricks including how to update, control access, and browse feature tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/workspace-feature-store/feature-tables](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/workspace-feature-store/feature-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can delete a feature table using the Feature Store UI or the [Feature Store Python API](<../python_api.md>).

Note

- Deleting a feature table can lead to unexpected failures in upstream producers and downstream consumers (models, endpoints, and scheduled jobs). You must delete published online stores with your cloud provider.
- When you delete a feature table using the API, the underlying Delta table is also dropped. When you delete a feature table from the UI, you must drop the underlying Delta table separately.

### Delete a feature table using the UI

1. On the feature table page, click ![Button Down](<../../_media/button_down_fd54f0_044ca6.png>) at the right of the feature table name and select **Delete**. If you do not have CAN MANAGE permission for the feature table, you will not see this option.

   ![Select delete from drop-down menu](<../../_media/feature_store_deletion_661702_361f3c.png>)
2. In the Delete Feature Table dialog, click **Delete** to confirm.
3. If you also want to [drop the underlying Delta table](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-drop-table), run the following command in a notebook.

   ```sql
   %sql DROP TABLE IF EXISTS <feature-table-name>;
   ```

### Delete a feature table using the Feature Store Python API

With Feature Store client v0.4.1 and above, you can use `drop_table` to delete a feature table. When you delete a table with `drop_table`, the underlying Delta table is also dropped.

```python
fs.drop_table(
  name='recommender_system.customer_features'
)
```
