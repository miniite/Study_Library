---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/environment/04_Environment_caching_and_custom_mod"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/environment"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up your environment - Environment caching and custom modules

[← Workspace base environments](<03_Workspace_base_environments.md>) · [overview ↑](<_index.md>) · section 4/4 of [Set up your environment](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - AI Runtime offers two managed Python environments for serverless GPU compute: a minimal Standard environment and a Databricks AI environment pre-loaded with PyTorch, Transformers, and other ML frameworks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/environment](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/environment); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### When are environments cached?

AI Runtime caches your notebook's environment, so when you reopen the notebook you don't need to reinstall packages. For details, see [Reset the environment dependencies](<../../18_Compute/dependencies/_index.md>).

Caching applies to interactive notebooks. Workloads run through the [`air` CLI](<../cli.md>) or scheduled as jobs don't use this cache; each run installs its dependencies fresh.

As a best practice, pin packages to a specific version so your cached environment stays valid and your runs stay reproducible.

### How do I import custom modules?

The following steps show how to use your own Python modules.

1. **Sync your code to the workspace.** Clone a Git repository into the workspace with a [Git folder](<../../23_Developers/repos.md>), or upload the files directly as [workspace files](<../../06_Data_guides/workspace.md>). Store shared code under `/Workspace/Shared` for team projects, or in a user folder for personal development. Keeping the code in a Git folder keeps it version controlled.
2. **Add the folder to `sys.path` and import it** at the top of your notebook or training script:

```python
import sys
sys.path.append("/Workspace/Shared/my-project/src")
from my_module import my_function
```

## Limitations

The following capabilities are not available on AI Runtime:

- **Spark functions**: You cannot import or use PySpark functions directly. AI Runtime is a Python-only environment; Spark is not available as a local runtime. However, Spark Connect is available for data loading. See [Load data on AI Runtime](<../dataloading.md>).
- **Databricks Runtime ML libraries**: Pre-installed packages are not a replacement for Databricks Runtime ML. Some ML libraries available in Databricks Runtime ML may not be pre-installed on AI Runtime.
- **Private artifacts**: AI Runtime does support private artifacts in certain cases. Contact your account team for more details.
