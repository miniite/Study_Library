---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/serve_custom_llms/04_Create_an_endpoint"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/serve-custom-llms"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Serve custom LLMs with Custom Model Serving - Create an endpoint

[← Serve your own model](<03_Serve_your_own_model.md>) · [Query your endpoint →](<05_Query_your_endpoint.md>) · section 4/6 of [Serve custom LLMs with Custom Model Serving](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Serve fine-tuned and open LLMs on Model Serving with vLLM. Test the model in a serverless GPU notebook, then deploy the same command.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/serve-custom-llms](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/serve-custom-llms); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Create the endpoint from the Serving UI or with the Databricks SDK, as the starter notebooks do. `workload_type` picks the GPU, and `workload_size` (`Small`, `Medium`, or `Large`) sets the number of replicas.

```python
ServedEntityInput(
    entity_name="<catalog>.<schema>.<model>",
    entity_version="<version>",
    workload_type=ServingModelWorkloadType.GPU_MEDIUM,
    workload_size="Small",
    scale_to_zero_enabled=False,
)
```

### Scale-to-zero and capacity

Currently custom llm endpoints don't autoscale dynamically, so size `workload_size` for your peak traffic.

With scale-to-zero, an idle endpoint stops all replicas. The next request waits one to several minutes while vLLM loads the model again and all replicas start up. Azure Databricks recommends turning off scale-to-zero for production traffic.

Warning

**Scale-up capacity is not guaranteed.** Whenever Azure Databricks needs to acquire a new GPU for your endpoint, such as on creation, on a `workload_size` increase, or when an endpoint wakes up from zero, the request can stop responding if the cloud provider has no GPU capacity in your region. This applies to all GPU types. Databricks mitigates this with warm pools and prereservation, which keep GPU capacity available and ready.
