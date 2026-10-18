---
id: "TOOLS/Databricks/MS_Learn/23_Developers/sparkr/02_Manage_code_with_notebooks_and_Dat"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sparkr/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Databricks for R developers - Manage code with notebooks and Databricks Git folders

[← Tutorials + Comparing SparkR and sparklyr](<01_Tutorials_Comparing_SparkR_and_spa.md>) · [Clusters →](<03_Clusters.md>) · section 2/5 of [Azure Databricks for R developers](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to work with Apache Spark from R using SparkR, sparklyr, and RStudio in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sparkr/](https://learn.microsoft.com/en-us/azure/databricks/sparkr/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks [notebooks](<../../20_Notebooks/notebooks.md>) support R. These notebooks provide functionality similar to that of Jupyter, but with additions such as built-in visualizations using big data, Apache Spark integrations for debugging and performance monitoring, and MLflow integrations for tracking machine learning experiments. Get started by [importing a notebook](<../../20_Notebooks/notebook_export_import.md#import-notebook>). Once you have access to a cluster, you can [attach a notebook](<../../20_Notebooks/notebook_compute.md#attach>) to the cluster and [run the notebook](<../../20_Notebooks/run_notebook.md>).

Azure Databricks [Git folders](<../repos.md>) allows users to synchronize notebooks and other files with Git repositories. Azure Databricks Git folders help with code versioning and collaboration, and it can simplify importing a full repository of code into Azure Databricks, viewing past notebook versions, and integrating with IDE development. Get started by [cloning a remote Git repository](<../git_operations_with_repos/_index.md>). You can then open or create notebooks with the repository clone, [attach the notebook](<../../20_Notebooks/notebook_compute.md#attach>) to a cluster, and [run the notebook](<../../20_Notebooks/run_notebook.md>).
