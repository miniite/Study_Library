---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/distributed_training/07_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/distributed-training"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Distributed training in notebooks - Limitations

[← Data loading](<06_Data_loading.md>) · [overview ↑](<_index.md>) · section 7/7 of [Distributed training in notebooks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Run distributed training across 8 H100 GPUs on AI Runtime with the Databricks AI Runtime SDK. The @distributed decorator supports PyTorch DDP, FSDP, and DeepSpeed with no cluster management.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/distributed-training](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/distributed-training); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- `@distributed` supports only a single node: it runs across the GPUs on the node your notebook is connected to. To train across multiple nodes, use the AI Runtime Databricks CLI. See [Use the Databricks CLI with AI Runtime](<../cli.md>).
- If you set `accelerator_type`, it must match the accelerator your notebook is connected to (for example, `"GPU_8xH100"`). A mismatch causes the workload to fail. The parameter is optional and auto-detected when omitted.
- AI Runtime supports GPU environment v4 and above. Custom timeouts (the `timeout` parameter) require GPU environment v5 and above.
- The decorator times out after 3 hours by default. Pass `timeout` in seconds to change it, or `timeout=None` to disable it.
- Execution runs within the lifecycle of the notebook. Terminating the notebook terminates the run.

## Additional resources

- For the `@distributed` decorator, `AcceleratorType`, and Ray APIs, see the [Databricks AI Runtime SDK API reference](https://api-docs.databricks.com/python/databricks-sdk-air/index.html).
- For patterns that make your training pipeline more efficient and resilient, see the [performance and resiliency guide](<../performance_and_resiliency/_index.md>).
- For end-to-end training scenarios, see [distributed training examples](<../gpu_distributed_training.md>).
