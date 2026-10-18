---
id: "TOOLS/Databricks/MS_Learn/23_Developers/settings_e2ab5f/02_Examples"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/settings"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles configuration - Examples

[← databricks.yml](<01_databricks_yml.md>) · [overview ↑](<_index.md>) · section 2/2 of [Declarative Automation Bundles configuration](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - Learn about Declarative Automation Bundles configuration file syntax. Bundles enable programmatic management of Azure Databricks workflows.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/settings](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/settings); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section contains some basic examples to help you understand how bundles work and how to structure the configuration.

Note

For configuration examples that demonstrate bundle features and common bundle use cases, see [Bundle configuration examples](<../examples_aa3d9c/_index.md>) and the [bundle examples repository in GitHub](https://github.com/databricks/bundle-examples).

The following example bundle configuration specifies a local file named `hello.py` that is in the same directory as bundle configuration file `databricks.yml`. It runs this notebook as a job using the remote cluster with the specified cluster ID. The remote workspace URL and workspace authentication credentials are read from the caller's local [configuration profile](<../config_profiles.md>) named `DEFAULT`.

```yaml
bundle:
  name: hello-bundle

resources:
  jobs:
    hello-job:
      name: hello-job
      tasks:
        - task_key: hello-task
          existing_cluster_id: 1234-567890-abcde123
          notebook_task:
            notebook_path: ./hello.py

targets:
  dev:
    default: true
```

The following example adds a target with the name `prod` that uses a different remote workspace URL and workspace authentication credentials, which are read from the caller's `.databrickscfg` file's matching `host` entry with the specified workspace URL. This job runs the same notebook but uses a different remote cluster with the specified cluster ID.

Note

Databricks recommends that you use the `host` mapping instead of the `default` mapping wherever possible, as this makes your bundle configuration files more portable. Setting the `host` mapping instructs the Databricks CLI to find a matching profile in your `.databrickscfg` file and then use that profile's fields to determine which Databricks authentication type to use. If multiple profiles with a matching `host` field exist, then you must use the `--profile` option on bundle commands to specify a profile to use.

Notice that you do not need to declare the `notebook_task` mapping within the `prod` mapping, as it falls back to use the `notebook_task` mapping within the top-level `resources` mapping, if the `notebook_task` mapping is not explicitly overridden within the `prod` mapping.

```yaml
bundle:
  name: hello-bundle

resources:
  jobs:
    hello-job:
      name: hello-job
      tasks:
        - task_key: hello-task
          existing_cluster_id: 1234-567890-abcde123
          notebook_task:
            notebook_path: ./hello.py

targets:
  dev:
    default: true
  prod:
    workspace:
      host: https://<production-workspace-url>
    resources:
      jobs:
        hello-job:
          name: hello-job
          tasks:
            - task_key: hello-task
              existing_cluster_id: 2345-678901-fabcd456
```

Use the following [bundle commands](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/bundle-commands) to validate, deploy, and run this job within the `dev` target. For details about the lifecycle of a bundle, see [Develop Declarative Automation Bundles](<../work_tasks/_index.md>).

```bash
# Because the "dev" target is set to "default: true",
# you do not need to specify "-t dev":
databricks bundle validate
databricks bundle deploy
databricks bundle run hello_job

# But you can still explicitly specify it, if you want or need to:
databricks bundle validate
databricks bundle deploy -t dev
databricks bundle run -t dev hello_job
```

To validate, deploy, and run this job within the `prod` target instead:

```bash
# You must specify "-t prod", because the "dev" target
# is already set to "default: true":
databricks bundle validate
databricks bundle deploy -t prod
databricks bundle run -t prod hello_job
```

For more modularization and better reuse of definitions and settings across bundles, split your bundle configuration into separate files:

```yaml
# databricks.yml

bundle:
  name: hello-bundle

include:
  - '*.yml'
```

```yaml
# hello-job.yml

resources:
  jobs:
    hello-job:
      name: hello-job
      tasks:
        - task_key: hello-task
          existing_cluster_id: 1234-567890-abcde123
          notebook_task:
            notebook_path: ./hello.py
```

```yaml
# targets.yml

targets:
  dev:
    default: true
  prod:
    workspace:
      host: https://<production-workspace-url>
    resources:
      jobs:
        hello-job:
          name: hello-job
          tasks:
            - task_key: hello-task
              existing_cluster_id: 2345-678901-fabcd456
```

## Additional resources

- [Configuration reference](<../reference_7081ff/_index.md>)
- [Declarative Automation Bundles resources](<../resources/_index.md>)
- [Bundle configuration examples](<../examples_aa3d9c/_index.md>)
- [Develop Declarative Automation Bundles](<../work_tasks/_index.md>)
