---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/feature_tables_uc/08_Delete_a_feature_table_in_Unity_Ca"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/uc/feature-tables-uc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Feature tables in Unity Catalog - Delete a feature table in Unity Catalog

[← Use tags with feature tables and features in Unity Catalog](<07_Use_tags_with_feature_tables_and_f.md>) · [overview ↑](<_index.md>) · section 8/8 of [Feature tables in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Create and work with feature tables in Unity Catalog. Update, browse, and govern feature tables using Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/uc/feature-tables-uc](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/uc/feature-tables-uc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can delete a feature table in Unity Catalog by directly deleting the Delta table in Unity Catalog using Catalog Explorer or using the [Feature Engineering Python API](<../python_api.md>).

Note

- Deleting a feature table can lead to unexpected failures in upstream producers and downstream consumers (models, endpoints, and scheduled jobs). You must delete published online stores with your cloud provider.
- When you delete a feature table in Unity Catalog, the underlying Delta table is also dropped.
- `drop_table` is not supported in Databricks Runtime 13.1 ML or below. Use SQL command to delete the table.

You can use Databricks SQL or `FeatureEngineeringClient.drop_table` to delete a feature table in Unity Catalog:

### Databricks SQL

```sql
DROP TABLE ml.recommender_system.customer_features;
```

### Python

```python
from databricks.feature_engineering import FeatureEngineeringClient
fe = FeatureEngineeringClient()
fe.drop_table(
  name='ml.recommender_system.customer_features'
)
```

## Share a feature table in Unity Catalog across workspaces or accounts

A feature table in Unity Catalog is accessible to all workspaces assigned to the table's Unity Catalog metastore.

To share a feature table with workspaces that are not assigned to the same Unity Catalog metastore, use [OpenSharing](<../../10_Data_sharing/opensharing/_index.md>).

## Troubleshooting

**Error message: `Feature tables must have a primary key`**

The feature table must have a primary key constraint. See [Use an existing Delta table in Unity Catalog as a feature table](#use-existing-uc-table).

## Example notebooks

The basic notebook shows how to create a feature table, use it to train a model, and run batch scoring using automatic feature lookup. It also shows the Feature Engineering UI, which you can use to search for features and understand how features are created and used.

#### Basic Feature Engineering in Unity Catalog example notebook

[Get notebook](https://docs.databricks.com/notebooks/source/machine-learning/feature-store-with-uc-basic-example.html)

The taxi example notebook illustrates the process of creating features, updating them, and using them for model training and batch inference.

#### Feature Engineering in Unity Catalog taxi example notebook

[Get notebook](https://docs.databricks.com/notebooks/source/machine-learning/feature-store-with-uc-taxi-example.html)
