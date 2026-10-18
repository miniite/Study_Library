---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_raydata_vllm_batch_inference"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-raydata-vllm-batch-inference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Qwen2.5-32B batch inference with Ray Data and vLLM

**Learn page, split into 7 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-raydata-vllm-batch-inference)

<!-- explainer:start -->
> **From Microsoft Learn** - Run multilingual batch inference with Ray Data and vLLM across 8 H100 GPUs on Databricks AI Runtime, then save results to Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-raydata-vllm-batch-inference](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-raydata-vllm-batch-inference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Open notebook version of this page](https://docs.databricks.com/notebooks/source/sgc-examples/sgc-raydata-vllm-batch-inference.html)

Use Qwen2.5-32B-Instruct to classify 16,000 multilingual voice-assistant utterances on an attached 8xH100 AI Runtime. This notebook shows how to:

- Build a balanced multilingual Ray Dataset from MASSIVE 1.1.
- Run one persistent vLLM model replica on each available GPU.
- Monitor the workload with the Ray dashboard and MLflow system metrics.
- Save complete prediction results as Parquet in a Unity Catalog volume.

Note

This example requires the Databricks AI environment version 5 or above.

## Sections (read in order)

1. [Connect to serverless GPU compute](<01_Connect_to_serverless_GPU_compute.md>)
2. [Configure Unity Catalog storage](<02_Configure_Unity_Catalog_storage.md>)
3. [Load and sample MASSIVE](<03_Load_and_sample_MASSIVE.md>)
4. [Define the vLLM predictor](<04_Define_the_vLLM_predictor.md>)
5. [Run and monitor batch inference](<05_Run_and_monitor_batch_inference.md>)
6. [Validate the results](<06_Validate_the_results.md>)
7. [Analyze prediction quality](<07_Analyze_prediction_quality.md>)
