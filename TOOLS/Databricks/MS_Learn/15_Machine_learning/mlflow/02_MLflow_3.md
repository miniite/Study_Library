---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/mlflow/02_MLflow_3"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# MLflow on Databricks - MLflow 3

[← What is MLflow?](<01_What_is_MLflow.md>) · [Agents and LLM applications →](<03_Agents_and_LLM_applications.md>) · section 2/5 of [MLflow on Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn about MLflow on Databricks. MLflow is the largest open source AI engineering platform for agents, LLMs, and ML models.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow/](https://learn.microsoft.com/en-us/azure/databricks/mlflow/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

MLflow 3 on Azure Databricks delivers state-of-the-art observability, evaluation, and prompt management for agents and LLM applications. For ML model development, MLflow 3 provides experiment tracking, model evaluation, a production model registry, and model deployment tools. Using MLflow 3 on Azure Databricks, you can:

- Centrally track and analyze the performance of your models, AI applications, and agents across all environments, from interactive queries in a development notebook through production batch or real-time serving deployments.

  
- Orchestrate evaluation and deployment workflows using Unity Catalog and access comprehensive status logs for each version of your model, AI application, or agent.

  
- View and access model metrics and parameters from the model version page in Unity Catalog and from the REST API.

  ![Model version page in Unity Catalog showing metrics from multiple runs.](<../../_media/uc_model_version_page_5ab7db_13b9db.png>)
- Annotate requests and responses (*traces*) for all of your AI applications and agents, enabling human experts and automated techniques (such as LLM-as-a-judge) to provide rich feedback. You can leverage this feedback to assess and compare the performance of application versions and to build datasets for improving quality.

  ![Traces tab of model page showing details of multiple traces.](<../../_media/model_details_traces_3f4c49_c6cd09.png>)

These capabilities simplify and streamline evaluation, deployment, debugging, and monitoring for all of your AI initiatives.

MLflow 3 also introduces the concepts of Logged Models and Deployment Jobs.

- [Logged Models](<../logged_model/_index.md>) help you track a model's progress throughout its lifecycle. When you log a model using `log_model()`, a `LoggedModel` is created that persists throughout the model's lifecycle, across different environments and runs, and contains links to artifacts such as metadata, metrics, parameters, and the code used to generate the model. You can use the Logged Model to compare models against each other, find the most performant model, and track down information during debugging.
- [Deployment jobs](<../deployment_job/_index.md>) can be used to manage the model lifecycle, including steps like evaluation, approval, and deployment. These model workflows are governed by Unity Catalog, and all events are saved to an activity log that is available on the model version page in Unity Catalog.

See the following articles to install and get started using MLflow 3.

- [Get started with MLflow 3 for models](<../mlflow_3_install/_index.md>).
- [Track and compare models using MLflow Logged Models](<../logged_model/_index.md>).
- [Model Registry improvements with MLflow 3](<../model_registry_3.md>).
- [MLflow 3 deployment jobs](<../deployment_job/_index.md>).

## Databricks-managed MLflow

Databricks provides a fully managed and hosted version of MLflow, building on the open source experience to make it more robust and scalable for enterprise use.
