---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/serve_custom_llms/06_Monitor_your_endpoint"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/serve-custom-llms"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Serve custom LLMs with Custom Model Serving - Monitor your endpoint

[← Query your endpoint](<05_Query_your_endpoint.md>) · [overview ↑](<_index.md>) · section 6/6 of [Serve custom LLMs with Custom Model Serving](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Serve fine-tuned and open LLMs on Model Serving with vLLM. Test the model in a serverless GPU notebook, then deploy the same command.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/serve-custom-llms](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/serve-custom-llms); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The endpoint's **Logs** tab shows your server's `stdout` and `stderr` live. The [logs API](https://docs.databricks.com/api/workspace/servingendpoints/logs) returns the same output.

Azure Databricks forwards your vLLM server's metrics and charts them on the endpoint's **Metrics** tab:

- Latency: time to first token, time per output token, request latency, and queue time.
- Load: requests running and waiting.
- KV cache: usage and hit rate.
- Throughput: prompt and generation tokens per second.

The [export metrics API](<../metrics_export_serving_endpoint/_index.md>) returns the same metrics in Prometheus format, so you can scrape them into Prometheus or Datadog.

With telemetry turned on, Azure Databricks also saves the server logs and the vLLM Prometheus metrics to Unity Catalog tables, so you can query them over longer periods. See [Persist custom model serving data to Unity Catalog](<../custom_model_serving_uc_logs/_index.md>).

## Pricing

You pay per GPU instance hour, the same as for other GPU custom model serving. See [Model Serving pricing](https://www.databricks.com/product/pricing/model-serving).

## Limitations and region availability

You log a custom LLM from AI Runtime, so custom LLM serving is available in the same regions as serverless GPU compute. Those are US regions on AWS and Azure. GCP isn't supported.

The following features are coming soon:

- LoRA adapters.
- Cross-region serving.
- Logging models outside AI Runtime, for example from Databricks Runtime or CPU serverless.

The following features aren't supported:

- KV-cache-aware routing.
- Route optimization.
