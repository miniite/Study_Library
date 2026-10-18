---
id: "TOOLS/Databricks/MS_Learn/23_Developers/sparkr/05_Machine_learning"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sparkr/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Databricks for R developers - Machine learning

[← Libraries](<04_Libraries.md>) · [overview ↑](<_index.md>) · section 5/5 of [Azure Databricks for R developers](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to work with Apache Spark from R using SparkR, sparklyr, and RStudio in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sparkr/](https://learn.microsoft.com/en-us/azure/databricks/sparkr/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks supports a wide variety of machine learning (ML) workloads, including traditional ML on tabular data, deep learning for computer vision and natural language processing, recommendation systems, graph analytics, and more. For general information about machine learning on Azure Databricks, see [Databricks Runtime for Machine Learning](<../../15_Machine_learning/machine_learning.md>).

For ML algorithms, you can use pre-installed libraries in [Databricks Runtime for Machine Learning](<../../15_Machine_learning/machine_learning.md>). You can also [install custom libraries](<../../18_Compute/libraries/_index.md>).

For machine learning operations (MLOps), Azure Databricks provides a managed service for the open source library MLflow. With [MLflow Tracking](<../../15_Machine_learning/tracking/_index.md>) you can record model development and save models in reusable formats. You can use the [MLflow Model Registry](<../../15_Machine_learning/manage_model_lifecycle/_index.md>) to manage and automate the promotion of models towards production. [Jobs](<../../07_Data_Engineering/jobs.md>) and [Model Serving](<../../15_Machine_learning/model_serving/_index.md>) allow hosting models as batch and streaming jobs as REST endpoints. For more information and examples, see the [MLflow on Databricks](<../../15_Machine_learning/mlflow/_index.md>) or the [MLflow R API docs](https://mlflow.org/docs/latest/R-api.html).

## R developer tools

In addition to Azure Databricks notebooks, you can also use the following R developer tools:

- [RStudio on Azure Databricks](<../rstudio.md>)
- [Shiny on Azure Databricks](<../shiny/_index.md>)
- [`renv` on Azure Databricks](<../renv.md>)

- Use SparkR and RStudio Desktop with [Databricks Connect](<../databricks_connect_fba110.md>).
- Use sparklyr and RStudio Desktop with [Databricks Connect](<../databricks_connect_fba110.md>).

## R session customization

In Databricks Runtime 12.2 LTS and above, R sessions can be customized by using site-wide profile (`.Rprofile`) files. R notebooks will source the file as R code during startup. To modify the file, find the value of `R_HOME` and modify `$R_HOME/etc/Rprofile.site`.

Azure Databricks has added configuration in the file to ensure proper functionality for [hosted RStudio](<../hosted_rstudio_server/_index.md>). Removing any of it may cause RStudio to not work as expected.

In Databricks Runtime 11.3 LTS and below, this behavior can be enabled by setting the environment variable `DATABRICKS_ENABLE_RPROFILE=true`.

## Additional resources

- [Knowledge Base](https://kb.databricks.com/r-azure.html)
