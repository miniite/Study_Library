---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/metrics_export_serving_endpoint/02_Prometheus_integration"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/metrics-export-serving-endpoint"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Track and export serving endpoint health metrics to Prometheus and Datadog - Prometheus integration

[← Requirements + Serving endpoint metrics definitions](<01_Requirements_Serving_endpoint_metr.md>) · [Datadog integration →](<03_Datadog_integration.md>) · section 2/3 of [Track and export serving endpoint health metrics to Prometheus and Datadog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to set up metric collection for your Model Serving endpoints with the metrics export API and common monitoring systems, Prometheus and Datadog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/metrics-export-serving-endpoint](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/metrics-export-serving-endpoint); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

Regardless of which type of deployment you have in your production environment, the scraping configuration should be similar.

The guidance in this section follows the Prometheus documentation to start a Prometheus service locally using docker.

1. Write a `yaml` config file and name it `prometheus.yml`. The following is an example:

   ```yaml
   global:
     scrape_interval: 1m
     scrape_timeout: 10s
   scrape_configs:
     - job_name: 'prometheus'
       metrics_path: '/api/2.0/serving-endpoints/[ENDPOINT_NAME]/metrics'
       scheme: 'https'
       authorization:
         type: 'Bearer'
         credentials: '[PAT_TOKEN]'

       static_configs:
         - targets: ['dbc-741cfa95-12d1.dev.databricks.com']
   ```
2. Start Prometheus locally with the following command:

   ```bash
      docker run \
      -p 9090:9090 \
      -v /path/to/prometheus.yml:/etc/prometheus/prometheus.yml \
      prom/prometheus
   ```
3. Navigate to `http://localhost:9090` to check if your local Prometheus service is up and running.
4. Check the Prometheus scraper status and debug errors from: `http://localhost:9090/targets?search=`
5. Once the target is fully up and running, you can query the provided metrics, like `cpu_usage_percentage` or `mem_usage_percentage`, in the UI.
