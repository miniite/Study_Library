---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/metrics_export_serving_endpoint/01_Requirements_Serving_endpoint_metr"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/metrics-export-serving-endpoint"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Track and export serving endpoint health metrics to Prometheus and Datadog - Requirements + Serving endpoint metrics definitions

[← overview](<_index.md>) · [Prometheus integration →](<02_Prometheus_integration.md>) · section 1/3 of [Track and export serving endpoint health metrics to Prometheus and Datadog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how to set up metric collection for your Model Serving endpoints with the metrics export API and common monitoring systems, Prometheus and Datadog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/metrics-export-serving-endpoint](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/metrics-export-serving-endpoint); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

- Read access to the desired endpoint and personal access token (PAT) which can be generated in **Settings** in the Azure Databricks UI to access the endpoint.
- An existing [model serving](<../model_serving/_index.md>) endpoint. You can validate this by checking the endpoint health with the following:

  ```bash
  curl -n -X GET -H "Authorization: Bearer [PAT]" https://[DATABRICKS_HOST]/api/2.0/serving-endpoints/[ENDPOINT_NAME]
  ```
- Validate the export metrics API:

  ```bash
  curl -n -X GET -H "Authorization: Bearer [PAT]" https://[DATABRICKS_HOST]/api/2.0/serving-endpoints/[ENDPOINT_NAME]/metrics
  ```

| Metric | Description |
| --- | --- |
| **Latency (ms)** | Captures the median (P50) and 99th percentile (P99) round-trip latency times within Azure Databricks. This does not include additional Databricks-related latencies like authentication and rate limiting |
| **Model inference latency (ms)** | Captures the median (P50) and 99th percentile (P99) time the served model spends computing a prediction, including any feature store lookups. Unlike **Latency (ms)**, which measures the total round-trip time, this isolates model execution time from time spent waiting in the request queue or in Azure Databricks infrastructure. View this metric from the Serving UI on the **Metrics** tab of your serving endpoint. |
| **Request queue time (ms)** | Captures the median (P50) and 99th percentile (P99) time a request waits in the server's request backlog before a replica begins processing it. Elevated queue time indicates the endpoint is under-provisioned for its incoming traffic; widening the compute scale-out range can reduce it. View this metric from the Serving UI on the **Metrics** tab of your serving endpoint. |
| **Request rate (per second)** | Measures the number of requests processed per second. This rate is calculated by totaling the number of requests within a minute and then dividing by 60 (the number of seconds in a minute). |
| **Request error rate (per second)** | Tracks the rate of 4xx and 5xx HTTP error responses per second. Similar to the request rate, it's computed by aggregating the total number of unsuccessful requests within a minute and dividing by 60. |
| **CPU usage (%)** | Shows the average CPU utilization percentage across all server replicas. In the context of Databricks infrastructure, a replica refers to virtual machine nodes. Depending on your configured concurrency settings, Databricks creates multiple replicas to manage model traffic efficiently. |
| **Memory usage (%)** | Shows the average memory utilization percentage across all server replicas. |
| **Provisioned concurrency** | Provisioned concurrency is the maximum number of parallel requests that the system can handle. Provisioned concurrency dynamically adjusts within the minimum and maximum limits of the compute scale-out range, varying in response to incoming traffic. |
| **GPU usage (%)** | Represents the average GPU utilization, as reported by the [NVIDIA DCGM](https://developer.nvidia.com/dcgm) exporter. If the instance type has multiple GPUs, each is tracked separately (such as, `gpu0`, `gpu1`, …, `gpuN`). The utilization is averaged across all server replicas and sampled once a minute. **Note:** The infrequent sampling means this metric is most accurate under a constant load. View this metric from the Serving UI on the **Metrics** tab of your serving endpoint. |
| **GPU memory usage (%)** | Indicates the average percentage of utilized frame buffer memory on each GPU based on NVIDIA DCGM exporter data. As with GPU usage, this metric is averaged across replicas and sampled every minute. It is most reliable under consistent load conditions. View this metric from the Serving UI on the **Metrics** tab of your serving endpoint. |
