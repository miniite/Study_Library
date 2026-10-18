---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/environment/02_Install_additional_packages"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/environment"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up your environment - Install additional packages

[← What environment to use](<01_What_environment_to_use.md>) · [Workspace base environments →](<03_Workspace_base_environments.md>) · section 2/4 of [Set up your environment](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - AI Runtime offers two managed Python environments for serverless GPU compute: a minimal Standard environment and a Databricks AI environment pre-loaded with PyTorch, Transformers, and other ML frameworks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/environment](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/environment); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can start from either a managed environment or a workspace base environment and install your own Python packages on top of it. How you install them depends on how you connect to AI Runtime.

### In a notebook

Install packages at the top of your notebook or training script with `%uv pip`, which installs with [uv](https://docs.astral.sh/uv/) and is faster than `%pip`. Pin versions so runs stay reproducible:

```python
%uv pip install "trl==1.1.0"
%uv pip install "transformers==5.5.4"
```

For the full `%pip` and `%uv pip` reference, including which environment versions support each, see [Manage libraries with `%uv` commands](<../../18_Compute/notebooks_python_libraries/_index.md>).

When you use the `@distributed` decorator for multi-GPU workloads, packages you install before you call `.distributed()` are automatically snapshotted and propagated to all distributed processes. The total size of installed packages must not exceed 15 GB. For more details, see  [Add dependencies to the notebook](<../../18_Compute/dependencies/_index.md>).

### With the CLI

The [`air` CLI](<../cli.md>) uses the same managed environments. Select one with `environment.version`, then list the packages to install on top of it under `environment.dependencies` in your workload YAML. The CLI installs them into the selected environment with [uv](https://docs.astral.sh/uv/), so you don't manage a separate virtual environment yourself:

```yaml
environment:
  version: '6'
  dependencies:
    - trl==1.1.0
    - transformers==5.5.4
```

To start from the Databricks AI environment instead, set `version` to an AI environment identifier such as `databricks_ai_v5`. For the full dependency format, supported install flags, and custom Docker image support, see [environment](<../yaml_config/02_environment.md#environment>).
