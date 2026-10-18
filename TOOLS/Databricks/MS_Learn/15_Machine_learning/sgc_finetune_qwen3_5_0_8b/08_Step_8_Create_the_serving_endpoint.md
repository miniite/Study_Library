---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_finetune_qwen3_5_0_8b/08_Step_8_Create_the_serving_endpoint"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-finetune-qwen3.5-0.8b"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Supervised fine-tuning (Full) and serving of Qwen3.5-0.8B - Step 8: Create the serving endpoint

[← Step 7: Log and register the model](<07_Step_7_Log_and_register_the_model.md>) · [Step 9: Query the endpoint →](<09_Step_9_Query_the_endpoint.md>) · section 8/9 of [Supervised fine-tuning (Full) and serving of Qwen3.5-0.8B](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/9)** - Fine-tune the Qwen3.5-0.8B language model on AI Runtime (serverless GPU) with TRL supervised fine-tuning, then serve it behind a vLLM Model Serving endpoint.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-finetune-qwen3.5-0.8b](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-finetune-qwen3.5-0.8b); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Create a Custom Foundation Model endpoint that serves the registered version. `create_and_wait` blocks until the endpoint is ready (up to 40 minutes for the first deploy; the container downloads the SOD artifacts and boots vLLM).

### Deploy the endpoint (optional)

The remaining steps deploy a managed serving endpoint. They require entrypoint-based Custom Foundation Model serving (Serverless Optimized Deployment). If `deploy_endpoint` is `false`, the notebook stops here.

```python
if not DEPLOY_ENDPOINT:
    dbutils.notebook.exit("deploy_endpoint=false: skipping managed serving endpoint deployment")
```

```python
from databricks.sdk import WorkspaceClient
from datetime import timedelta
from databricks.sdk.service.serving import EndpointCoreConfigInput, ServedEntityInput

served_entities = [
    ServedEntityInput(
        entity_name=UC_MODEL_NAME,
        entity_version=str(model_version.version),
        workload_type=WORKLOAD_TYPE,
        workload_size=WORKLOAD_SIZE,
        scale_to_zero_enabled=SCALE_TO_ZERO_ENABLED,
    )
]

w = WorkspaceClient()

# Create the endpoint, or update it in place if an endpoint of this name already exists,
# so the notebook is safe to re-run. The first deploy can take up to ~40 minutes while the
# container downloads the Serverless Optimized Deployment artifacts and boots vLLM.
existing = {e.name for e in w.serving_endpoints.list()}
if ENDPOINT_NAME in existing:
    print(f"Updating existing endpoint: {ENDPOINT_NAME}")
    w.serving_endpoints.update_config_and_wait(
        name=ENDPOINT_NAME, served_entities=served_entities, timeout=timedelta(minutes=40)
    )
else:
    print(f"Creating endpoint: {ENDPOINT_NAME}")
    config = EndpointCoreConfigInput(name=ENDPOINT_NAME, served_entities=served_entities)
    w.serving_endpoints.create_and_wait(
        name=ENDPOINT_NAME, config=config, timeout=timedelta(minutes=40)
    )
```
