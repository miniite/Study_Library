---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/metrics_export_serving_endpoint/03_Datadog_integration"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/metrics-export-serving-endpoint"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Track and export serving endpoint health metrics to Prometheus and Datadog - Datadog integration

[← Prometheus integration](<02_Prometheus_integration.md>) · [overview ↑](<_index.md>) · section 3/3 of [Track and export serving endpoint health metrics to Prometheus and Datadog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to set up metric collection for your Model Serving endpoints with the metrics export API and common monitoring systems, Prometheus and Datadog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/metrics-export-serving-endpoint](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/metrics-export-serving-endpoint); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Datadog](https://docs.datadoghq.com/) has a variety of agents that can be deployed in different environments.

For demonstration purposes, the following launches a Mac OS agent locally that scrapes the metrics endpoint in your Databricks host. The configuration for using other agents are in a similar pattern.

Note

The preliminary set up for this example is based on the free edition.

Datadog also offers a Azure Databricks integration that connects Datadog to your model serving endpoints to monitor endpoint metrics without code. See the Datadog documentation for how to connect your [model serving configuration](https://docs.datadoghq.com/integrations/databricks/?tab=driveronly#model-serving-configuration) to Datadog.

1. Register a Datadog account.
2. Install OpenMetrics integration in your [account dashboard](https://app.datadoghq.com/integrations), so Datadog can accept and process OpenMetrics data.
3. Follow the [Datadog documentation](https://app.datadoghq.com/account/settings#agent/mac) to get your Datadog agent up and running. For this example, use the DMG package option to have everything installed including `launchctl` and `datadog-agent`.
4. Locate your OpenMetrics configuration. For this example, the configuration is at `~/.datadog-agent/conf.d/openmetrics.d/conf.yaml.default`. The following is an example configuration `yaml` file.

   ```yaml
    instances:
     - openmetrics_endpoint: https://[DATABRICKS_HOST]/api/2.0/serving-endpoints/[ENDPOINT_NAME]/metrics

      metrics:
      - cpu_usage_percentage:
          name: cpu_usage_percentage
          type: gauge
      - mem_usage_percentage:
          name: mem_usage_percentage
          type: gauge
      - provisioned_concurrent_requests_total:
          name: provisioned_concurrent_requests_total
          type: gauge
      - request_4xx_count_total:
          name: request_4xx_count_total
          type: gauge
      - request_5xx_count_total:
          name: request_5xx_count_total
          type: gauge
      - request_count_total:
          name: request_count_total
          type: gauge
      - request_latency_ms:
          name: request_latency_ms
          type: histogram
      - model_prediction_latency_ms:
          name: model_prediction_latency_ms
          type: histogram
      - model_queue_time_ms:
          name: model_queue_time_ms
          type: histogram

      tag_by_endpoint: false

      send_distribution_buckets: true

      headers:
        Authorization: Bearer [PAT]
        Content-Type: application/openmetrics-text
   ```
5. Start datadog agent using `launchctl start com.datadoghq.agent`.
6. Every time you need to make changes to your config, you need to restart the agent to pick up the change.

   ```bash
    launchctl stop com.datadoghq.agent
    launchctl start com.datadoghq.agent
   ```
7. Check the agent health with `datadog-agent health`.
8. Check agent status with `datadog-agent status`. You should be able to see a response like the following. If not, debug with the error message. Potential issues may be due to an expired PAT token, or an incorrect URL.

   ```bash
    openmetrics (2.2.2)
    -------------------
      Instance ID: openmetrics: xxxxxxxxxxxxxxxx [OK]
      Configuration Source: file:/opt/datadog-agent/etc/conf.d/openmetrics.d/conf.yaml.default
      Total Runs: 1
      Metric Samples: Last Run: 2, Total: 2
      Events: Last Run: 0, Total: 0
      Service Checks: Last Run: 1, Total: 1
      Average Execution Time : 274ms
      Last Execution Date : 2022-09-21 23:00:41 PDT / 2022-09-22 06:00:41 UTC (xxxxxxxx)
      Last Successful Execution Date : 2022-09-21 23:00:41 PDT / 2022-09-22 06:00:41 UTC (xxxxxxx)
   ```
9. Agent status can also be seen from the UI at:<http://127.0.0.1:5002/>.

   If your agent is fully up and running, you can navigate back to your Datadog dashboard to query the metrics. You can also create a monitor or alert based on the metric data:<https://app.datadoghq.com/monitors/create/metric>.
