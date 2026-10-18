---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/inference_tables_serving_endpoints/07_Fast_inference_table_for_custom_mo"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/inference-tables-serving-endpoints"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Log requests and responses for serving endpoints (legacy) - Fast inference table for custom model serving endpoints

[← Agent inference table schemas](<06_Agent_inference_table_schemas.md>) · [Limitations →](<08_Limitations.md>) · section 7/8 of [Log requests and responses for serving endpoints (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Log requests and responses from model serving endpoints to inference tables to monitor model quality, debug production issues, and build training data (legacy).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/inference-tables-serving-endpoints](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/inference-tables-serving-endpoints); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For CPU (custom model) serving endpoints, AI Gateway (legacy) delivers request and response payloads to the inference table through endpoint telemetry, so rows are typically available within seconds.

The inference table (`{catalog_name}.{schema_name}.{model_name}_payload`) is a view over a telemetry logs table (`{catalog_name}.{schema_name}.{model_name}_otel_logs`). When the inference table is enabled, request and response payloads are written to `_otel_logs`, and the `_payload` view reads from it. Query the `_payload` view to read requests and responses.

Note

The `_otel_logs` telemetry logs table is created in the same catalog and schema as the inference table and remains visible even when you enable only the inference table — this is expected, because `_payload` is a view over it. When only the inference table is enabled, `_otel_logs` contains only the inference-table request and response data; it does not include the additional fields present when other telemetry signals (logs, spans, or metrics) are enabled.

The fast inference table uses Zerobus on the backend to deliver telemetry, so it is subject to the same limitations and quotas as Zerobus. See [Zerobus Ingest quotas](https://learn.microsoft.com/en-us/azure/databricks/ingestion/zerobus-quotas).

Note

Endpoint telemetry delivery and sampling apply to CPU custom model serving endpoints only. Endpoints that serve provisioned throughput, external models, Foundation Model API workloads, or agents follow the delivery behavior in [Limitations](#limits).

### Sampling

Sampling is a capability of the fast inference table: for CPU custom model serving endpoints, you can configure the fraction of requests that are logged. Sampling lowers logging volume on high-throughput endpoints while keeping a representative sample of traffic.

- **Default**: 100%. All requests are logged unless you set a lower rate.
- **Range**: 0% to 100%, stored as a `sampling_fraction` between 0 and 1.
- Each logged row records the applied rate in its `sampling_fraction` column.

To set the rate in the UI, enter a **Sampling rate (%)** when you enable inference tables in the AI Gateway section. To set it programmatically, specify `sampling_fraction` in the endpoint's telemetry configuration.

## Internal checkpoint volume

To support inference tables enabled by AI Gateway (legacy), Azure Databricks creates an internal volume in the inference table's schema. The volume has a system-generated name of the form `<catalog>.<schema>.<payload table ID>_checkpoints`. Deleting this volume can leave the inference tables malformed. Azure Databricks automatically deletes the volume when you delete the corresponding serving endpoint.
