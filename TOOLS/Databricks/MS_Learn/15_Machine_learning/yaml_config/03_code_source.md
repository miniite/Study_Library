---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/yaml_config/03_code_source"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/cli/yaml-config"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Workload YAML reference - code\_source

[← environment](<02_environment.md>) · [permissions →](<04_permissions.md>) · section 3/4 of [Workload YAML reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Reference for AI Runtime workload YAML configurations used with the Databricks CLI, including compute, environment, code, and run fields.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/cli/yaml-config](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/cli/yaml-config); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Type:** Map

The `code_source` object packages local code for the workload.

| Key | Type | Description |
| --- | --- | --- |
| `root_path` | string | Required when `code_source` is set. The local directory to package. The directory must exist when the CLI stages the run. |
| `remote_volume` | string | A Unity Catalog volume location for the uploaded archive. Must start with `/Volumes/`. Defaults to a workspace location. |
| `include_paths` | list of strings | Paths to include relative to `root_path`. Entries must be nonempty and relative, and cannot contain `..`. Omit the key to include all selected files. An empty list is not valid. |
| `git` | object | Pins the code source snapshot to a local Git branch or commit. |

If you omit `git`, the CLI packages the working tree, including uncommitted and untracked files that are not excluded by Git ignore rules. A relative `root_path` resolves from the directory that contains the workload YAML file.

### git

**Type:** Map

The `git` object supports the following keys:

| Key | Type | Description |
| --- | --- | --- |
| `branch` | string | Required when `commit` is omitted. Packages the local HEAD of the branch. Selected files cannot contain uncommitted changes. |
| `commit` | string | Required when `branch` is omitted. Packages a commit from the local Git object store. Mutually exclusive with `branch`. |

##### Example

The following example packages selected paths from the local `main` branch:

```yaml
code_source:
  root_path: ./src
  include_paths:
    - training
    - configs
  git:
    branch: main
```

## env\_variables

**Type:** Map of strings

The `env_variables` key contains plain environment variable names and string values. A name cannot also appear in `secrets`.

##### Example

```yaml
env_variables:
  BATCH_SIZE: '32'
  LEARNING_RATE: '0.001'
```

## idempotency\_token

**Type:** String

The `idempotency_token` key identifies repeated submissions. A repeated submission with the same token returns the existing run. The CLI generates a UUID when this key is omitted. The `--idempotency-key` command flag takes precedence.

## max\_retries

**Type:** Integer

The `max_retries` key specifies the number of retries after the initial attempt. The value must be nonnegative. Default: `3`.

## mlflow\_artifact\_location

**Type:** String

The `mlflow_artifact_location` key contains a `dbfs:/` URI or `/Volumes/` path. If you omit this key, a new experiment uses the default DBFS location, and an existing experiment uses its configured artifact location. For an existing experiment, the value must match the experiment's artifact location.

## mlflow\_experiment\_directory

**Type:** String

The `mlflow_experiment_directory` key contains the workspace directory for the experiment. The path must start with `/Workspace`.

## mlflow\_run\_name

**Type:** String

The `mlflow_run_name` key contains the run name. If you omit this key, the run name defaults to the value of `experiment_name`.

## parameters

**Type:** Map

The `parameters` key contains free-form nested values. The CLI serializes the values to `hyperparameters.yaml` with the other launch artifacts.

##### Example

```yaml
parameters:
  learning_rate: 0.001
  model:
    hidden_size: 1024
```
