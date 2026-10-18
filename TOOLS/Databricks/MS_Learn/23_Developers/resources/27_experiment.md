---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/27_experiment"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - experiment

[← database\_instance](<26_database_instance.md>) · [external\_location (Unity Catalog) →](<28_external_location_Unity_Catalog.md>) · section 27/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 27/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

The experiment resource allows you to define [MLflow experiments](https://docs.databricks.com/api/workspace/experiments/createexperiment) in a bundle. For information about MLflow experiments, see [Organize training runs with MLflow experiments](<../../15_Machine_learning/experiments/_index.md>).

Experiments are supported in [Python for Declarative Automation Bundles](<../python_f37fab/_index.md>). See [databricks.bundles.experiments](https://databricks.github.io/cli/python/databricks.bundles.experiments.html).

```yaml
experiments:
  <experiment-name>:
    <experiment-field-name>: <experiment-field-value>
```

| Key | Type | Description |
| --- | --- | --- |
| `artifact_location` | String | The location where artifacts for the experiment are stored. The location must include a URI scheme such as `dbfs:` or `s3:`. To store artifacts in a Unity Catalog volume (recommended, requires MLflow 2.15.0 or above), use a path of the form `dbfs:/Volumes/<catalog>/<schema>/<volume>/<path>`. See [Create experiment from the workspace](<../../15_Machine_learning/experiments/_index.md>). |
| `lifecycle` | Map | Contains the lifecycle settings for a resource. It controls the behavior of the resource when it is deployed or destroyed. See [lifecycle](#lifecycle). *Added in Databricks CLI version 0.268.0* |
| `name` | String | The friendly name that identifies the experiment. An experiment name must be an absolute path in the Databricks workspace, for example `/Workspace/Users/someone@example.com/my_experiment`. |
| `permissions` | Sequence | The experiment's permissions. See [permissions](<../reference_7081ff/05_permissions.md#permissions>). |
| `tags` | Sequence | Additional metadata key-value pairs. See [tags](https://docs.databricks.com/api/workspace/experiments/createexperiment#tags). To set a description for the experiment, use the `mlflow.note.content` tag. To attach a serverless budget policy, use the `mlflow.workload_creation_policy_id` tag. See [Attribute usage with serverless usage policies](<../../25_Administration/budget_policies.md>). |

#### Example

The following example defines an experiment that all users can view:

```yaml
resources:
  experiments:
    experiment:
      name: /Workspace/Users/someone@example.com/my_experiment
      permissions:
        - level: CAN_READ
          group_name: users
      tags:
        - key: mlflow.note.content
          value: MLflow experiment used to track runs
```
