---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/environment"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/environment"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up your environment

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/environment)

<!-- explainer:start -->
> **From Microsoft Learn** - AI Runtime offers two managed Python environments for serverless GPU compute: a minimal Standard environment and a Databricks AI environment pre-loaded with PyTorch, Transformers, and other ML frameworks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/environment](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/environment); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

AI Runtime provides two managed Python environments for serverless GPU compute. The Standard environment includes `cuda`. As of environment version 5, `torch` and `torchvision` are no longer pre-installed. The Databricks AI environment is pre-loaded with PyTorch, Transformers, and other ML and deep learning frameworks. Choose the Standard environment for full control over your dependency stack, or the AI environment for a ready-to-use training setup. You can start from either environment and install more packages yourself.

Key points on this page:

- Choose the **Standard** environment for full control over dependencies, or the **Databricks AI** environment for a ready-to-use ML stack.
- Standard includes `cuda`. As of environment version 5, `torch` and `torchvision` are not pre-installed. The AI environment adds PyTorch, Transformers, and more.
- Install more packages with `%uv pip install` (environment version 5 and above) or `%pip install` in a notebook, or with `environment.dependencies` in the CLI.

## Sections (read in order)

1. [What environment to use](<01_What_environment_to_use.md>)
2. [Install additional packages](<02_Install_additional_packages.md>)
3. [Workspace base environments](<03_Workspace_base_environments.md>)
4. [Environment caching and custom modules](<04_Environment_caching_and_custom_mod.md>)
