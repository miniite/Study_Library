---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/tutorial_kmeans_clustering_udtf/03_Step_3_Create_the_Unity_Catalog_fu"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/tutorial-kmeans-clustering-udtf"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: K-means clustering - Step 3: Create the Unity Catalog function

[← Step 2: Create the YAML for the operator](<02_Step_2_Create_the_YAML_for_the_ope.md>) · [Step 4: Test with sample data →](<04_Step_4_Test_with_sample_data.md>) · section 3/4 of [Tutorial: K-means clustering](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Build a Python UDTF user-defined operator for Lakeflow Designer that runs k-means clustering with scikit-learn over an entire input dataset.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/tutorial-kmeans-clustering-udtf](https://learn.microsoft.com/en-us/azure/databricks/designer/tutorial-kmeans-clustering-udtf); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Combine the YAML configuration and Python handler class into a single `CREATE FUNCTION` statement.

The example creates the function in `main.example_output`. Create the schema first if it doesn't exist:

```sql
CREATE SCHEMA IF NOT EXISTS main.example_output
```

```sql
CREATE OR REPLACE FUNCTION main.example_output.k_means(
    input_data TABLE,
    id_column STRING,
    columns ARRAY<STRING>,
    k INT
)
RETURNS TABLE (
    id STRING,
    cluster_id INT
)
LANGUAGE PYTHON
HANDLER 'SklearnKMeans'
AS $$
"""
schema: user-defined-operator-v0.1.0
type: uc-udtf
name: K-Means Clustering
id: kmeans
version: "1.0.0"
description: Perform K-Means clustering on selected columns
config:
  type: object
  properties:
    k:
      type: number
      title: Number of Clusters
      default: 3
      minimum: 1
      maximum: 100
      x-ui:
        widget: number
    id_column:
      type: string
      title: ID Column
      x-ui:
        widget: select
        optionsSource:
          type: inputColumns
          port: input_data
    columns:
      type: array
      items:
        type: string
      title: Feature Columns
      x-ui:
        widget: multi-select
        optionsSource:
          type: inputColumns
          port: input_data
  required:
    - k
    - id_column
    - columns
  additionalProperties: false
ports:
  input:
    - name: input_data
      title: Input Data
  output:
    - name: output
      title: Clustered Data
"""

class SklearnKMeans:
    def __init__(self):
        self.id_col = None
        self.feature_cols = None
        self.k = None
        self.rows = []
        self.features = []

    def eval(self, row, id_column, columns, k):
        if self.id_col is None:
            self.id_col = id_column
        if self.feature_cols is None:
            self.feature_cols = columns
        if self.k is None:
            self.k = max(1, int(k))

        row_dict = row.asDict(recursive=False)
        self.rows.append(row_dict)

        feats = []
        for c in self.feature_cols:
            v = row_dict.get(c)
            if v is None:
                v = 0.0
            feats.append(float(v))
        self.features.append(feats)

    def terminate(self):
        import numpy as np
        from sklearn.cluster import KMeans

        if not self.rows:
            return

        X = np.asarray(self.features, dtype=float)
        n_samples = X.shape[0]
        n_clusters = min(self.k, n_samples)

        model = KMeans(
            n_clusters=n_clusters,
            n_init=10,
            random_state=42
        )
        labels = model.fit_predict(X)

        for row_dict, label in zip(self.rows, labels):
            yield str(row_dict[self.id_col]), int(label)
$$
```
