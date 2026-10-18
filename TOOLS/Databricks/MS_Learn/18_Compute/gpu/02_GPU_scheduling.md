---
id: "TOOLS/Databricks/MS_Learn/18_Compute/gpu/02_GPU_scheduling"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/gpu"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# GPU-enabled compute - GPU scheduling

[← Overview + Create a GPU compute](<01_Overview_Create_a_GPU_compute.md>) · [NVIDIA GPU driver, CUDA, and cuDNN →](<03_NVIDIA_GPU_driver_CUDA_and_cuDNN.md>) · section 2/4 of [GPU-enabled compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn about GPU-enabled Azure Databricks compute, when to use them, what they require, and how to create them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/gpu](https://learn.microsoft.com/en-us/azure/databricks/compute/gpu); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

GPU scheduling distributes Spark tasks efficiently across a large number of GPUs.

Databricks Runtime supports GPU-aware scheduling from Apache Spark 3.0. Azure Databricks preconfigures it on GPU compute.

Note

GPU scheduling is not enabled on single-node compute.

### GPU scheduling for AI and ML

`spark.task.resource.gpu.amount` is the only Spark config related to GPU-aware scheduling that you may need to configure.
The default configuration uses one GPU per task, which is a good baseline for distributed inference workloads and distributed training if you use all GPU nodes.

To reduce communication overhead during distributed training, Databricks recommends setting `spark.task.resource.gpu.amount` to the number of GPUs per worker node in the compute [Spark configuration](<../configure/10_Advanced_settings.md#spark-configuration>). This creates only one Spark task for each Spark worker and assigns all GPUs in that worker node to the same task.

To increase parallelization for distributed deep learning inference, you can set `spark.task.resource.gpu.amount` to fractional values such as 1/2, 1/3, 1/4, … 1/N. This creates more Spark tasks than there are GPUs, allowing more concurrent tasks to handle inference requests in parallel. For example, if you set `spark.task.resource.gpu.amount` to `0.5`, `0.33`, or `0.25`, then the available GPUs will be split among double, triple, or quadruple the number of tasks.

### GPU indices

For PySpark tasks, Azure Databricks automatically remaps assigned GPU(s) to zero-based indices. For the default configuration that uses one GPU per task, you can use the default GPU without checking which GPU is assigned to the task.
If you set multiple GPUs per task, for example, 4, the indices of the assigned GPUs are always 0, 1, 2, and 3. If you do need the physical indices of the assigned GPUs, you can get them from the `CUDA_VISIBLE_DEVICES` environment variable.

If you use Scala, you can get the indices of the GPUs assigned to the task from `TaskContext.resources().get("gpu")`.
