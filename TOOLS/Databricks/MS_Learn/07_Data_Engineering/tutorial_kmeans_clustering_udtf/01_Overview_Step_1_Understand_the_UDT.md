---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/tutorial_kmeans_clustering_udtf/01_Overview_Step_1_Understand_the_UDT"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/tutorial-kmeans-clustering-udtf"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: K-means clustering - Overview + Step 1: Understand the UDTF handler pattern

[← overview](<_index.md>) · [Step 2: Create the YAML for the operator →](<02_Step_2_Create_the_YAML_for_the_ope.md>) · section 1/4 of [Tutorial: K-means clustering](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Build a Python UDTF user-defined operator for Lakeflow Designer that runs k-means clustering with scikit-learn over an entire input dataset.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/tutorial-kmeans-clustering-udtf](https://learn.microsoft.com/en-us/azure/databricks/designer/tutorial-kmeans-clustering-udtf); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Overview

This tutorial steps you through creating a UDTF user-defined operator using Python. The operator performs K-Means clustering on selected columns, allowing users to:

- Choose which columns to use as features.
- Specify the number of clusters.
- Get back a table with cluster assignments for each row.

A UDTF is implemented as a Python class with three key methods:

- **`__init__()`**: Called once before any rows are processed to initialize state.
- **`eval(row, ...)`**: Called for each input row to accumulate data.
- **`terminate()`**: Called after all rows are processed to yield results.

This pattern allows the UDTF to:

1. Collect all data points during `eval()` calls
2. Train the K-Means model in `terminate()`
3. Yield clustered results row by row

The `__init__` method runs once before any rows are processed. It sets up the state that persists across `eval()` calls: the configuration (ID column, feature columns, cluster count) and the accumulators for row data and features.

```python
class SklearnKMeans:
    def __init__(self):
        # State set here persists across eval() calls for use in terminate()
        self.id_col = None
        self.feature_cols = None
        self.k = None
        self.rows = []
        self.features = []
```

`eval()` is called once per input row. It captures the configuration from the first row, then accumulates each row and its numeric feature values.

```python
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
```

Note

The `row` parameter in `eval()` is a PySpark Row object. Use `.asDict()` to convert it to a dictionary for easier access.

`terminate()` runs after all rows are accumulated. It trains the K-Means model on the collected features and yields one output row per input row, pairing each row's ID with its assigned cluster.

```python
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
```
