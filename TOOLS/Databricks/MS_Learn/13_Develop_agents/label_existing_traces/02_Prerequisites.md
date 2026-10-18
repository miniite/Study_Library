---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/label_existing_traces/02_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/expert-feedback/label-existing-traces"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable experts and collaborators to label traces - Prerequisites

[← When to label existing traces](<01_When_to_label_existing_traces.md>) · [Step 1: Create an app with tracing →](<03_Step_1_Create_an_app_with_tracing.md>) · section 2/8 of [Enable experts and collaborators to label traces](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Use the MLflow Review App to have domain experts review and label existing agent traces, collecting structured feedback and ground-truth expectations for evaluation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/expert-feedback/label-existing-traces](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/human-feedback/expert-feedback/label-existing-traces); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- You must install MLflow and its required packages. The features described in this guide require MLflow version 3.14.0 or above. Run the following command to install or upgrade the MLflow SDK, including extras needed for Azure Databricks integration:

  ```bash
  pip install --upgrade "mlflow[databricks]>=3.14.0" openai "databricks-connect>=16.1"
  ```

  The examples on this page access traces stored in Unity Catalog. Configure a SQL warehouse before you run them:

  ```python
  import os

  os.environ["MLFLOW_TRACING_SQL_WAREHOUSE_ID"] = "<SQL_WAREHOUSE_ID>"
  ```
- Your development environment must be connected to the [MLflow Experiment](<../core_concepts/_index.md>) where your agent traces are logged.

  - Follow [What is agent observability and quality?](<../agent_observability_and_quality.md>) to connect your development environment.
- Domain experts must have all of the following to use the Review App to label existing traces:

  - **Account provisioning**: The reviewer must be provisioned in your Azure Databricks account. Account admins can use account-level SCIM provisioning to sync users from your identity provider, or manually register users and groups. See [User and group management](<../../25_Administration/scim.md>) for details.
  - **Workspace access entitlement**: The reviewer must have the **Workspace access** entitlement for the workspace that hosts the experiment. The Review App loads traces through workspace UI routes that require this entitlement, so account provisioning alone is not enough. See [Assign a user to a workspace](<../../25_Administration/users/_index.md>) to assign entitlements.
  - **Databricks SQL access entitlement**: The reviewer must also have the **Databricks SQL access** entitlement, because the Review App queries a SQL warehouse to display traces and record labels.
  - **Experiment access**: `CAN_EDIT` permission on the MLflow experiment.
