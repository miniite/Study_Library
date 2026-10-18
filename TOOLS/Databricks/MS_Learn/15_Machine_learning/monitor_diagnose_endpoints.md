---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/monitor_diagnose_endpoints"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/monitor-diagnose-endpoints"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor model quality and endpoint health

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/monitor-diagnose-endpoints)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about Model Serving's monitoring and observability capabilities for deployed models and their endpoints.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/monitor-diagnose-endpoints](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/monitor-diagnose-endpoints); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Model Serving provides advanced tooling for monitoring the quality and health of models and their deployments. The following table is an overview of each monitoring tool available.

| Tool | Description | Purpose | Access |
| --- | --- | --- | --- |
| [Ephemeral service logs](https://docs.databricks.com/api/workspace/servingendpoints/logs) | Captures `stdout` and `stderr` streams from the model serving endpoint. | Useful for debugging during model deployment. Use `logging.warning(...)` or `logging.error(...)` for immediate display in the logs. | Accessible using the **Logs tab** in the Serving UI. Logs are streamed in real-time and can be exported through the API. |
| [OpenTelemetry for custom model serving endpoints](<custom_model_serving_uc_logs/_index.md>) | Persists standard system logs, custom application logs, metrics, and traces to Unity Catalog Delta tables using OpenTelemetry for long-term retention. | Useful for historical debugging, compliance requirements, and analyzing production issues using SQL queries. | Configure telemetry settings in the Serving UI or API when creating the endpoint. Query logs using Unity Catalog SQL or Azure Databricks notebooks. |
| [Build logs](https://docs.databricks.com/api/workspace/servingendpoints/buildlogs) | Displays output from the process which automatically creates a production-ready Python environment for the model serving endpoint. | Useful for diagnosing model deployment and dependency issues. | Available upon completion of the model serving build under **Build logs** in the **Logs** tab. Logs can be exported through the API. These logs are retained for up to thirty (30) days. |
| [Endpoint health metrics](<metrics_export_serving_endpoint/_index.md>) | Provides insights into infrastructure metrics like latency, request rate, error rate, CPU usage, and memory usage. | Important for understanding the performance and health of the serving infrastructure. | Available by default in the Serving UI for the last 14 days. Data can also be streamed to observability tools in real-time. |
| [AI Gateway-enabled inference tables](<../12_Unity_Gateway/inference_tables_serving_endpoints/_index.md>) | Automatically logs online prediction requests and responses into Delta tables managed by Unity Catalog for endpoints that serve custom models, external models, or provisioned throughput workloads. | Use this tool for monitoring and debugging model quality or responses, generating training data sets, or conducting compliance audits. | Can be enabled for existing and new model serving endpoints when enabling [AI Gateway](<../28_AI_governance/ai_gateway.md>) features using the Serving UI or REST API. |

Tip

Use these monitoring tools to identify performance bottlenecks and optimize your endpoints. For comprehensive optimization strategies, see [Optimize Model Serving endpoints for production](<production_optimization/_index.md>).

## Additional resources

- [Track and export serving endpoint health metrics to Prometheus and Datadog](<metrics_export_serving_endpoint/_index.md>)
- [Monitor model serving costs](<../25_Administration/model_serving_cost.md>)
- [Debugging guide for Model Serving](<model_serving_debug/_index.md>)
- [Optimize Model Serving endpoints for production](<production_optimization/_index.md>)
