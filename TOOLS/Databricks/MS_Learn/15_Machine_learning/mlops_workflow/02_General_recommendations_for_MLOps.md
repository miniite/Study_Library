---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/mlops_workflow/02_General_recommendations_for_MLOps"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/mlops/mlops-workflow"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# MLOps workflows on Azure Databricks - General recommendations for MLOps

[← What is MLOps?](<01_What_is_MLOps.md>) · [Development stage →](<03_Development_stage.md>) · section 2/5 of [MLOps workflows on Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn the recommended Databricks MLOps workflow to optimize performance and efficiency of your machine learning production systems.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/mlops/mlops-workflow](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/mlops/mlops-workflow); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section includes some general recommendations for MLOps on Databricks with links for more information.

### Create a separate environment for each stage

An execution environment is the place where models and data are created or consumed by code. Each execution environment consists of compute instances, their runtimes and libraries, and automated jobs.

Databricks recommends creating separate environments for the different stages of ML code and model development with clearly defined transitions between stages. The workflow described in this article follows this process, using the common names for the stages:

- [Development](#development-stage)
- [Staging](#staging-stage)
- [Production](#production-stage)

Other configurations can also be used to meet the specific needs of your organization.

### Access control and versioning

Access control and versioning are key components of any software operations process. Databricks recommends the following:

- **Use Git for version control.** Pipelines and code should be stored in Git for version control. Moving ML logic between stages can then be interpreted as moving code from the development branch, to the staging branch, to the release branch. Use [Databricks Git folders](<../../23_Developers/repos.md>) to integrate with your Git provider and sync notebooks and source code with Databricks workspaces. Databricks also provides additional tools for Git integration and version control; see [Developer tools use cases](<../../23_Developers/dev_tools.md>).
- **Store data in a lakehouse architecture using Delta tables.** Data should be stored in a [lakehouse architecture](<../../02_What_is_Databricks/lakehouse.md>) in your cloud account. Both raw data and feature tables should be stored as [Delta tables](<../../21_Tables/delta/_index.md>) with access controls to determine who can read and modify them.
- **Manage model development with MLflow.** You can use [MLflow](<../mlflow/_index.md>) to track the model development process and save code snapshots, model parameters, metrics, and other metadata.
- **Use Models in Unity Catalog to manage the model lifecycle.** Use [Models in Unity Catalog](<../manage_model_lifecycle/_index.md>) to manage model versioning, governance, and deployment status.

### Deploy code, not models

In most situations, Databricks recommends that during the ML development process, you promote *code*, rather than *models*, from one environment to the next. Moving project assets this way ensures that all code in the ML development process goes through the same code review and integration testing processes. It also ensures that the production version of the model is trained on production code. For a more detailed discussion of the options and trade-offs, see [Model deployment patterns](<../deployment_patterns.md>).

## Recommended MLOps workflow

The following sections describe a typical MLOps workflow, covering each of the three stages: development, staging, and production.

This section uses the terms “data scientist” and “ML engineer” as archetypal personas; specific roles and responsibilities in the MLOps workflow will vary between teams and organizations.
