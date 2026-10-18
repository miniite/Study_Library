---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_raydata_vllm_batch_inference/02_Configure_Unity_Catalog_storage"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-raydata-vllm-batch-inference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Qwen2.5-32B batch inference with Ray Data and vLLM - Configure Unity Catalog storage

[← Connect to serverless GPU compute](<01_Connect_to_serverless_GPU_compute.md>) · [Load and sample MASSIVE →](<03_Load_and_sample_MASSIVE.md>) · section 2/7 of [Qwen2.5-32B batch inference with Ray Data and vLLM](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Run multilingual batch inference with Ray Data and vLLM across 8 H100 GPUs on Databricks AI Runtime, then save results to Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-raydata-vllm-batch-inference](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-raydata-vllm-batch-inference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the widgets to specify an existing Unity Catalog catalog, schema, and volume. The notebook stores the MASSIVE cache and Parquet predictions in this volume. You need these privileges:

- `USE CATALOG` on the catalog and `USE SCHEMA` on the schema.
- `READ VOLUME` and `WRITE VOLUME` on the volume.

Each MLflow run writes predictions to its own subdirectory under the configured Parquet output root.

```python
widget_defaults = {
    "uc_catalog": "main",
    "uc_schema": "default",
    "uc_volume": "ray_data",
}
for widget_name, default_value in widget_defaults.items():
    dbutils.widgets.text(widget_name, default_value)

CATALOG = dbutils.widgets.get("uc_catalog")
SCHEMA = dbutils.widgets.get("uc_schema")
VOLUME = dbutils.widgets.get("uc_volume")

volume_path = f"/Volumes/{CATALOG}/{SCHEMA}/{VOLUME}"
parquet_output_root = f"{volume_path}/sgc-raydata-vllm-batch-inference"
massive_cache_path = f"{volume_path}/hf-cache/amazon-massive-1.1"
print(f"Parquet output root: {parquet_output_root}")
print(f"Dataset cache: {massive_cache_path}")
```

## Start Ray

`ray_init()` starts Ray on the attached compute and prints the dashboard URL for this notebook. The Ray connection remains active while the notebook stays connected. The actor pool uses the GPU count reported by Ray, so each available GPU runs one vLLM model replica.

```python
import ray
from serverless_gpu import ray_init

ray_context = ray_init()
ACTOR_COUNT = int(ray.cluster_resources().get("GPU", 0))
if ACTOR_COUNT < 1:
    raise RuntimeError("Ray did not detect a GPU. Attach GPU compute and run the notebook again.")
print(f"Ray detected {ACTOR_COUNT} GPUs; using {ACTOR_COUNT} predictor actors.")
```
