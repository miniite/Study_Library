---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/custom_models/05_Expectations_and_limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/custom-models"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Custom models overview - Expectations and limitations

[← Deployment container and dependencies](<04_Deployment_container_and_dependenc.md>) · [Anaconda licensing notice for legacy models →](<06_Anaconda_licensing_notice_for_lega.md>) · section 5/7 of [Custom models overview](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Learn about logging custom models, compute types, dependencies, and expectations for Model Serving.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/custom-models](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/custom-models); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

The information in this section does not apply to endpoints that serve foundation models or external models.

The following sections describe known expectations and limitations for serving custom models using Model Serving.

### Endpoint creation and update expectations

- **Deployment time**: Deploying a newly registered model version involves packaging the model and its model environment and provisioning the model endpoint itself. This process can take approximately 10 minutes, but may take longer depending on model complexity, size, and dependencies.
- **Zero-downtime updates**: Azure Databricks performs a zero-downtime update of endpoints by keeping the existing endpoint configuration up until the new one becomes ready. Doing so reduces risk of interruption for endpoints that are in use. During this update process, you are billed for both the old and new endpoint configurations until the transition is complete.
- **Request timeout**: If model computation takes longer than 597 seconds, requests will time out.

Important

Databricks performs occasional zero-downtime system updates and maintenance on existing Model Serving endpoints. During maintenance, Databricks reloads models. If a model fails to reload, the endpoint update is marked as failed and the existing endpoint configuration continues to serve requests. Make sure your customized models are robust and are able to reload at any time.

### Endpoint scaling expectations

Serving endpoints automatically scale based on traffic and the capacity of provisioned concurrency units.

- **Provisioned concurrency:** The maximum number of parallel requests the system can handle. Estimate the required concurrency using the formula: provisioned concurrency = queries per second (QPS) \* model execution time (s). To validate your concurrency configuration, see [Load testing for serving endpoints](<../what_is_load_test.md>).
- **Scaling behavior:** Endpoints scale up almost immediately with increased traffic and scale down every five minutes to match reduced traffic. Nodes are ready to serve traffic after the model is downloaded and pass health checks; the model size and load time determine how long this takes.
- **Scale to zero:** Scale to zero is an optional feature for endpoints that allows them to scale down to zero after 30 minutes of inactivity. The first request after scaling to zero experiences a "cold start," leading to higher latency. Scaling up from zero usually takes 10-20 seconds, but can sometimes take minutes. There is no SLA on scale from zero latency.
- **Route optimization:** For high QPS and low latency use cases, [route optimization](<../route_optimization.md>) is the optimal and recommended option to improve performance.
- **Express deployments:** For faster endpoint deployment speed, use [express deployments](<../express_deployments/_index.md>).

Warning

Scale to zero should not be used for production workloads that require consistent uptime or guaranteed response times. For latency-sensitive applications or endpoints requiring continuous availability, disable scale to zero.

### GPU workload limitations

The following are limitations for serving endpoints with GPU workloads:

- Container image creation for GPU serving takes longer than image creation for CPU serving due to model size and increased installation requirements for models served on GPU.
- When deploying very large models, the deployment process might timeout if the container build and model deployment exceed a 60-minute duration, or the container build might fail with "No space left on device" error due to storage limitations. For large language models, use [Foundation Model APIs](<../../12_Unity_Gateway/foundation_model_apis.md>) instead.
- Autoscaling for GPU serving takes longer than for CPU serving.
- GPU capacity is not guaranteed when scaling to zero. GPU endpoints might expect extra high latency for the first request after scaling to zero.
