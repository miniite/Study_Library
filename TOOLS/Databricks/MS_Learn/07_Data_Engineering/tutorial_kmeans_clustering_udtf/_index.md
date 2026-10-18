---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/tutorial_kmeans_clustering_udtf"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/designer/tutorial-kmeans-clustering-udtf"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: K-means clustering

**Learn page, split into 4 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/designer/tutorial-kmeans-clustering-udtf)

<!-- explainer:start -->
> **From Microsoft Learn** - Build a Python UDTF user-defined operator for Lakeflow Designer that runs k-means clustering with scikit-learn over an entire input dataset.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/designer/tutorial-kmeans-clustering-udtf](https://learn.microsoft.com/en-us/azure/databricks/designer/tutorial-kmeans-clustering-udtf); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this tutorial, you build a Python user-defined table function (UDTF) operator for Lakeflow Designer that runs K-means clustering with scikit-learn. UDTFs are well-suited to machine learning tasks that process entire datasets. For background on user-defined operators, see [User-defined operators in Lakeflow Designer](<../user_operators/_index.md>).

## Sections (read in order)

1. [Overview + Step 1: Understand the UDTF handler pattern](<01_Overview_Step_1_Understand_the_UDT.md>)
2. [Step 2: Create the YAML for the operator](<02_Step_2_Create_the_YAML_for_the_ope.md>)
3. [Step 3: Create the Unity Catalog function](<03_Step_3_Create_the_Unity_Catalog_fu.md>)
4. [Step 4: Test with sample data](<04_Step_4_Test_with_sample_data.md>)
