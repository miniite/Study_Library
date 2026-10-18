---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/environment/01_What_environment_to_use"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/environment"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up your environment - What environment to use

[← overview](<_index.md>) · [Install additional packages →](<02_Install_additional_packages.md>) · section 1/4 of [Set up your environment](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - AI Runtime offers two managed Python environments for serverless GPU compute: a minimal Standard environment and a Databricks AI environment pre-loaded with PyTorch, Transformers, and other ML frameworks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/environment](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/environment); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

AI Runtime offers two managed Python environments, the Standard environment and the Databricks AI environment.

| Environment | Key characteristics | When to use |
| --- | --- | --- |
| Standard environment | Minimal; includes `cuda`. As of [environment version 5](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/five-gpu#standard-environment), `torch` and `torchvision` are no longer pre-installed. | You want full control over your dependency stack and prefer to install only what you need |
| Databricks AI environment | Pre-loaded with popular ML frameworks (PyTorch, Transformers, and more) | You want a complete environment for training, fine-tuning, and experimentation without manual dependency management |

You can also use a [workspace base environment](<../../18_Compute/dependencies/_index.md>) that a workspace admin has built for AI Runtime. See [Build for serverless GPU compute (AI Runtime)](<../../25_Administration/base_environment/04_Add_a_base_environment_to_your_wor.md#build-for-serverless-gpu-compute-ai-runtime>).

To choose an environment in a notebook, open the **Environment** side panel and select a [base environment](<../../18_Compute/dependencies/_index.md>):



### Standard environment (minimal environment)

A minimal, stable environment containing only the required packages for AI Runtime operation. The environment includes `cuda` for GPU support. As of environment version 5, `torch` and `torchvision` are no longer pre-installed. Install the versions your workload needs with `%uv pip install` or `%pip install`. For the packages installed in each environment version, see the release notes below.

Best for: Users who want full control over their dependency stack and prefer to install only what they need.

To select: In the **Environment** side panel, choose **Standard v6** as your base environment.

For more details about package versions installed in different versions, see the release notes:

- [GPU environment 6](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/six-gpu#standard-environment)
- [GPU environment 5](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/five-gpu#standard-environment)
- [GPU environment 4](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/four-gpu#standard-environment)

### Databricks AI environment

Available in environment 4 and later. The AI environment is built on top of the Standard environment with common runtime packages and packages specific to machine learning on GPUs. Pre-installed packages include:

- PyTorch (with CUDA support)
- Transformers (Hugging Face)
- And additional ML/DL dependencies

Best for: ML practitioners who want a complete environment for training workloads, fine-tuning, and experimentation without manual dependency management.

To select: In the **Environment** side panel, choose **AI v6** as your base environment.

For more details about package versions installed in different versions, see the release notes:

- [AI environment 6](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/six-gpu#ai-environment)
- [AI environment 5](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/five-gpu#ai-environment)
- [AI environment 4](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/four-gpu#ai-environment)
