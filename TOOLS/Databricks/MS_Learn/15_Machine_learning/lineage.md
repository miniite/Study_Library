---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/lineage"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/lineage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Feature governance and lineage

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/lineage)

<!-- explainer:start -->
> **From Microsoft Learn** - Databricks Feature Store tracks lineage across feature tables, functions, and models in Unity Catalog, so you can view the lineage graph in Catalog Explorer.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/lineage](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/lineage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks Feature Store governs access to feature tables and automatically tracks lineage across the feature tables, functions, and models used to build a model.

For information about monitoring the performance of a served model and changes in feature table data, see [Data profiling](<../27_Unity_Catalog/data_profiling/_index.md>).

## Control access to feature tables

Access control for feature tables in Unity Catalog is managed by Unity Catalog. See [Unity Catalog privileges](<../27_Unity_Catalog/manage_privileges/_index.md>).

## View feature table, function, and model lineage

When you log a model using `FeatureEngineeringClient.log_model`, the features used in the model are automatically tracked and can be viewed in the **Lineage** tab of Catalog Explorer. In addition to feature tables, Python UDFs that are used to compute on-demand features are also tracked.

## How to capture lineage of a feature table, function, or model

Lineage information tracking feature tables and functions used in models is automatically captured when you call `log_model`. See the following example code.

```python
from databricks.feature_engineering import FeatureEngineeringClient, FeatureLookup, FeatureFunction
fe = FeatureEngineeringClient()

features = [
    FeatureLookup(
        table_name = "main.on_demand_demo.restaurant_features",
        feature_names = ["latitude", "longitude"],
        rename_outputs={"latitude": "restaurant_latitude", "longitude": "restaurant_longitude"},
        lookup_key = "restaurant_id",
        timestamp_lookup_key = "ts"
    ),
    FeatureFunction(
        udf_name="main.on_demand_demo.extract_user_latitude",
        output_name="user_latitude",
        input_bindings={"blob": "json_blob"},
    ),
    FeatureFunction(
        udf_name="main.on_demand_demo.extract_user_longitude",
        output_name="user_longitude",
        input_bindings={"blob": "json_blob"},
    ),
    FeatureFunction(
        udf_name="main.on_demand_demo.haversine_distance",
        output_name="distance",
        input_bindings={"x1": "restaurant_longitude", "y1": "restaurant_latitude", "x2": "user_longitude", "y2": "user_latitude"},
    )
]

training_set = fe.create_training_set(
    label_df, feature_lookups=features, label="label", exclude_columns=["restaurant_id", "json_blob", "restaurant_latitude", "restaurant_longitude", "user_latitude", "user_longitude", "ts"]
)

class IsClose(mlflow.pyfunc.PythonModel):
    def predict(self, ctx, inp):
        return (inp['distance'] < 2.5).values

model_name = "fe_packaged_model"
mlflow.set_registry_uri("databricks-uc")

fe.log_model(
    IsClose(),
    model_name,
    flavor=mlflow.pyfunc,
    training_set=training_set,
    registered_model_name=registered_model_name
)
```

## View the lineage of a feature table, model, or function

To view the lineage of a feature table, model, or function, follow these steps:

1. Navigate to the table, model version, or function page in Catalog Explorer.
2. Select the **Lineage** tab. The left sidebar shows Unity Catalog components that were logged with this table, model version, or function.

   ![Lineage tab on model page in Catalog Explorer](<../_media/model_page_lineage_tab_207ecf_dfa973.png>)
3. Click **See lineage graph**. The lineage graph appears. For details about exploring the lineage graph, see [Lineage in Unity Catalog](<../27_Unity_Catalog/data_lineage/_index.md>).

   ![lineage screen](<../_media/lineage_graph_8f5e24_cc4d83.png>)
4. To close the lineage graph, click ![close button for lineage graph](<../_media/close_lineage_graph_561f14_f6d27e.png>) in the upper-right corner.
