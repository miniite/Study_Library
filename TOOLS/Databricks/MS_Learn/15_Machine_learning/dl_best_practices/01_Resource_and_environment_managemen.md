---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/dl_best_practices/01_Resource_and_environment_managemen"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/dl-best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for deep learning on Azure Databricks - Resource and environment management

[← overview](<_index.md>) · [Best practices for loading data →](<02_Best_practices_for_loading_data.md>) · section 1/4 of [Best practices for deep learning on Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn best practices for each stage of deep learning model development in Databricks from resource management to model serving.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/dl-best-practices](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/train-model/dl-best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks helps you to both customize your deep learning environment and keep the environment consistent across users.

### Customize the development environment

With Databricks Runtime, you can customize your development environment at the notebook, cluster, and job levels.

- Use [notebook-scoped Python libraries](<../../18_Compute/notebooks_python_libraries/_index.md>) or [notebook-scoped R libraries](<../../18_Compute/notebooks_r_libraries.md>) to use a specific set or version of libraries without affecting other cluster users.
- [Install libraries at the cluster level](<../../18_Compute/cluster_libraries.md>) to standardize versions for a team or a project.
- Set up an Azure Databricks [job](<../../07_Data_Engineering/jobs.md>) to ensure that a repeated task runs in a consistent, unchanging environment.

### Use cluster policies

You can create [cluster policies](<../../25_Administration/policies/_index.md>) to guide data scientists to the right choices, such as using a Single Node cluster for development and using an autoscaling cluster for large jobs.

### Consider A100 GPUs for deep learning workloads

A100 GPUs are an efficient choice for many deep learning tasks, such as training and tuning large language models, natural language processing, object detection and classification, and recommendation engines.

- Databricks supports A100 GPUs on all clouds. For the complete list of supported GPU types, see [Supported instance types](<../../18_Compute/gpu/_index.md>).
- A100 GPUs usually have limited availability. Contact your cloud provider for resource allocation, or consider reserving capacity in advance.

### GPU scheduling

To maximize your GPUs for distributed deep learning training and inference, optimize GPU scheduling. See [GPU scheduling](<../../18_Compute/gpu/02_GPU_scheduling.md#gpu-scheduling>).
