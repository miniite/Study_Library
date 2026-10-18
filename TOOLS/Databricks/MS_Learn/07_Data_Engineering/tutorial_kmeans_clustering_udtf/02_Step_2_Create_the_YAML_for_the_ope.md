---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/tutorial_kmeans_clustering_udtf/02_Step_2_Create_the_YAML_for_the_ope"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/tutorial-kmeans-clustering-udtf"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: K-means clustering - Step 2: Create the YAML for the operator

[← Overview + Step 1: Understand the UDTF handler pattern](<01_Overview_Step_1_Understand_the_UDT.md>) · [Step 3: Create the Unity Catalog function →](<03_Step_3_Create_the_Unity_Catalog_fu.md>) · section 2/4 of [Tutorial: K-means clustering](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Build a Python UDTF user-defined operator for Lakeflow Designer that runs k-means clustering with scikit-learn over an entire input dataset.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/tutorial-kmeans-clustering-udtf](https://learn.microsoft.com/en-us/azure/databricks/designer/tutorial-kmeans-clustering-udtf); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The YAML configuration defines how the operator appears in Lakeflow Designer. For this operator:

- **Number parameter** (`k`): Number of clusters to create
- **Select widget** (`id_column`): Dropdown populated with columns from input table
- **Multi-select widget** (`columns`): Multiple feature columns selection
- **`optionsSource`**: Automatically populates dropdowns from input table schema
- **Input port**: Specifies this operator accepts tabular data

```yaml
schema: user-defined-operator-v0.1.0
type: uc-udtf
name: K-Means Clustering
id: kmeans
version: '1.0.0'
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
```

See [User-defined operator YAML reference](<../operators_yaml_ref/_index.md>) for a comprehensive guide to all available properties, data types, widgets, and options.
