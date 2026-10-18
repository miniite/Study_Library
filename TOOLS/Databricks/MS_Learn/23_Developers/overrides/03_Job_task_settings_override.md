---
id: "TOOLS/Databricks/MS_Learn/23_Developers/overrides/03_Job_task_settings_override"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/overrides"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Override with target settings - Job task settings override

[← Cluster settings overrides](<02_Cluster_settings_overrides.md>) · [overview ↑](<_index.md>) · section 3/3 of [Override with target settings](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to override or join top-level settings with target settings in Declarative Automation Bundles.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/overrides](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/overrides); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use the `tasks` mapping within a job definition to join the job tasks settings in a top-level `resources` mapping with the job task settings in a `targets` mapping, for example:

```yaml
# ...
resources:
  jobs:
    <some-unique-programmatic-identifier-for-this-job>:
      # ...
      tasks:
        - task_key: <some-unique-programmatic-identifier-for-this-task>
          # Task settings.

targets:
  <some-unique-programmatic-identifier-for-this-target>:
    resources:
      jobs:
        <the-matching-programmatic-identifier-for-this-job>:
          # ...
          tasks:
            - task_key: <the-matching-programmatic-identifier-for-this-key>
              # Any more task settings to join with the settings from the
              # resources mapping for the matching top-level task_key.
          # ...
```

To join the top-level `resources` mapping and the `targets` mapping for the same task, the task mappings' `task_key` must be set to the same value.

If any job task setting is defined both in the top-level `resources` mapping and the `targets` mapping for the same `task`, then the setting in the `targets` mapping takes precedence over the setting in the top-level `resources` mapping.

### Example 1: Job task settings defined in multiple resource mappings and with no settings conflicts

In this example, `spark_version` in the top-level `resources` mapping is combined with `node_type_id` and `num_workers` in the `resources` mapping in `targets` to define the settings for the `task_key` named `my-task`:

```yaml
# ...
resources:
  jobs:
    my-job:
      name: my-job
      tasks:
        - task_key: my-key
          new_cluster:
            spark_version: 13.3.x-scala2.12

targets:
  development:
    resources:
      jobs:
        my-job:
          name: my-job
          tasks:
            - task_key: my-task
              new_cluster:
                node_type_id: Standard_DS3_v2
                num_workers: 1
          # ...
```

When you run `databricks bundle validate` for this example, the resulting graph is as follows (ellipses indicate omitted content, for brevity):

```json
{
  "...": "...",
  "resources": {
    "jobs": {
      "my-job": {
        "tasks": [
          {
            "new_cluster": {
              "node_type_id": "Standard_DS3_v2",
              "num_workers": 1,
              "spark_version": "13.3.x-scala2.12"
            },
            "task-key": "my-task"
          }
        ],
        "...": "..."
      }
    }
  }
}
```

### Example 2: Conflicting job task settings defined in multiple resource mappings

In this example, `spark_version`, and `num_workers` are defined both in the top-level `resources` mapping and in the `resources` mapping in `targets`. `spark_version` and `num_workers` in the `resources` mapping in `targets` take precedence over `spark_version` and `num_workers` in the top-level `resources` mapping. This defines the settings for the `task_key` named `my-task` (ellipses indicate omitted content, for brevity):

```yaml
# ...
resources:
  jobs:
    my-job:
      name: my-job
      tasks:
        - task_key: my-task
          new_cluster:
            spark_version: 13.3.x-scala2.12
            node_type_id: Standard_DS3_v2
            num_workers: 1

targets:
  development:
    resources:
      jobs:
        my-job:
          name: my-job
          tasks:
            - task_key: my-task
              new_cluster:
                spark_version: 12.2.x-scala2.12
                num_workers: 2
          # ...
```

When you run `databricks bundle validate` for this example, the resulting graph is as follows:

```json
{
  "...": "...",
  "resources": {
    "jobs": {
      "my-job": {
        "tasks": [
          {
            "new_cluster": {
              "node_type_id": "Standard_DS3_v2",
              "num_workers": 2,
              "spark_version": "12.2.x-scala2.12"
            },
            "task_key": "my-task"
          }
        ],
        "...": "..."
      }
    }
  }
}
```
