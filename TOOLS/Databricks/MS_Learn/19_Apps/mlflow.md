---
id: "TOOLS/Databricks/MS_Learn/19_Apps/mlflow"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/mlflow"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Add an MLflow experiment resource to a Databricks app

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/mlflow)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to add MLflow experiments as Databricks Apps resources for tracking and managing AI applications, agents, LLMs, and ML models.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/mlflow](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/mlflow); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Add [MLflow experiments](<../15_Machine_learning/experiments/_index.md>) as Databricks Apps resources to enable experiment tracking for your AI applications, agents, LLMs, and ML models. MLflow experiments provide a structured way to organize and log runs, track parameters, metrics, and artifacts throughout the AI application development lifecycle.

When you add an MLflow experiment as a resource, your app can:

- Debug agents and LLM applications with execution traces
- Evaluate agent and LLM application quality with scorers
- Manage and version prompt templates for LLM applications
- Log ML model training runs with parameters, metrics, and artifacts
- Retrieve experiment data, metadata, and run history

## Add an MLflow experiment resource

Before you add an MLflow experiment as a resource, review the [app resource prerequisites](<resources.md#resources-prereqs>).

1. In the **App resources** section when you create or edit an app, click **+ Add resource** > **MLflow experiment**.
2. Choose an MLflow experiment from the list of available experiments in your workspace.
3. Select the appropriate permission level for your app:
   - **Can read:** Grants the app permission to view experiment metadata, runs, parameters, and metrics. Use for apps that display experiment results.
   - **Can edit:** Grants the app permission to modify experiment settings and metadata.
   - **Can manage:** Grants the app full administrative access to the experiment.
4. (Optional) Specify a custom resource key, which is how you reference the experiment in your app configuration. The default key is `experiment`.

When you add an MLflow experiment resource:

- Azure Databricks grants your app's [service principal](<auth/01_App_authorization.md#app-authorization>) the specified permissions on the selected experiment.
- The app can log training runs and access experiment data through the MLflow Tracking API.
- Access is scoped to the selected experiment only. Your app can't access other experiments unless you add them as separate resources.

Note

An MLflow experiment resource grants workspace-level permissions on the experiment. If the experiment stores traces in Unity Catalog, [add the four Unity Catalog trace tables as app resources](#uc-traces). Access to traces in these tables is governed by Unity Catalog privileges, not experiment permissions.

## Environment variables

When you deploy an app with an MLflow experiment resource, Azure Databricks exposes the experiment ID through environment variables that you can reference using the `valueFrom` field in your `app.yaml` configuration.

**Example configuration:**

```yaml
env:
  - name: MLFLOW_EXPERIMENT_ID
    valueFrom: experiment # Use your custom resource key if different
```

**Using the experiment ID in your application:**

```python
import os
import mlflow

# Access the experiment using the injected environment variable
experiment_id = os.getenv("MLFLOW_EXPERIMENT_ID")

# Set the experiment for tracking
mlflow.set_experiment(experiment_id=experiment_id)

# Log parameters and metrics
with mlflow.start_run():
    mlflow.log_param("learning_rate", 0.01)
    mlflow.log_metric("accuracy", 0.95)
    mlflow.log_artifact("model.pkl")
```

For more information, see [Access environment variables from resources](<environment_variables.md#access-resources>).

## Store MLflow traces in Unity Catalog

To write MLflow traces from an app to Unity Catalog, first [create an experiment with a Unity Catalog trace location](<../13_Develop_agents/trace_unity_catalog/_index.md>). Specify a table prefix so that the names of the four trace tables are predictable.

Add the experiment to the app with `CAN_EDIT` permission. Then add each of the following Unity Catalog tables as a separate app resource with `MODIFY` permission:

- `<table_prefix>_otel_annotations`
- `<table_prefix>_otel_logs`
- `<table_prefix>_otel_metrics`
- `<table_prefix>_otel_spans`

The `MODIFY` permission grants the app's service principal both `MODIFY` and `SELECT` on each table. Databricks Apps also automatically grants `USE CATALOG` and `USE SCHEMA` on the parent catalog and schema.

The following Declarative Automation Bundles example configures the experiment and its four trace tables as app resources:

```yaml
resources:
  apps:
    my_app:
      name: 'my-app'
      source_code_path: ./app
      resources:
        - name: 'experiment'
          experiment:
            experiment_id: '<experiment-id>'
            permission: 'CAN_EDIT'
        - name: 'trace-annotations'
          uc_securable:
            securable_full_name: '<catalog>.<schema>.<table_prefix>_otel_annotations'
            securable_type: 'TABLE'
            permission: 'MODIFY'
        - name: 'trace-logs'
          uc_securable:
            securable_full_name: '<catalog>.<schema>.<table_prefix>_otel_logs'
            securable_type: 'TABLE'
            permission: 'MODIFY'
        - name: 'trace-metrics'
          uc_securable:
            securable_full_name: '<catalog>.<schema>.<table_prefix>_otel_metrics'
            securable_type: 'TABLE'
            permission: 'MODIFY'
        - name: 'trace-spans'
          uc_securable:
            securable_full_name: '<catalog>.<schema>.<table_prefix>_otel_spans'
            securable_type: 'TABLE'
            permission: 'MODIFY'
```

For all Unity Catalog tracing requirements, including permissions needed to create and manage the tables, see [Store OpenTelemetry traces in Unity Catalog](<../13_Develop_agents/trace_unity_catalog/_index.md>).

## Remove an MLflow Experiment resource

When you remove an MLflow Experiment resource from an app, the app's service principal loses access to the experiment. The experiment itself remains unchanged and continues to be available for other users and applications that have appropriate permissions.

## Best practices

Follow these best practices when you work with MLflow experiment resources:

- Organize experiments logically by project or model type to improve discoverability.
- Use consistent naming conventions for runs and parameters across your organization.
- Consider experiment retention policies and storage management for long-running projects.
