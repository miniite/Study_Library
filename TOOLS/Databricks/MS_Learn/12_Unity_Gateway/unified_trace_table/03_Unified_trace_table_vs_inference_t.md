---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/unified_trace_table/03_Unified_trace_table_vs_inference_t"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/unified-trace-table"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor all AI activity using the unified trace table - Unified trace table vs. inference tables

[← What is the unified trace table?](<02_What_is_the_unified_trace_table.md>) · [Consume the unified trace table →](<04_Consume_the_unified_trace_table.md>) · section 3/8 of [Monitor all AI activity using the unified trace table](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Monitor all AI activity across model services, MCP services, and agents using the unified trace table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/unified-trace-table](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/unified-trace-table); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The unified trace table is the recommended approach for new deployments. Inference tables remain available but are designed for single model-service endpoint, request/response monitoring only. For more on inference tables, see [Log requests and responses to inference tables](<../inference_tables.md>).

|  | Unified trace table | Inference tables |
| --- | --- | --- |
| **Scope** | All Unity Gateway model services and MCP services, in one table | Per model serving endpoint, one table each |
| **Setup** | One-time setup by metastore admin; applies to all services across all workspaces attached to the metastore | Must be enabled per endpoint |
| **Schema** | OpenTelemetry spans | Databricks-specific (requires post-processing) |
| **Agentic workflows** | All hops land in one table; shared trace IDs to reconstruct a full multi-hop trace are coming soon | Fragmented across per-endpoint tables |
| **MLflow compatibility** | Spans use MLflow-compatible OTel schema that MLflow tools can read directly | Requires manual trace extraction |
| **Owner** | Metastore admin who creates the table | Endpoint owner |
| **Access control** | Default: metastore admins only. Grant others access with Unity Catalog permissions plus ABAC row filter policies | Separate Unity Catalog ACLs per endpoint |

## Enable the unified trace table

This is a one-time operation performed by a metastore admin. The table lives at a Unity Catalog path you choose (for example, `<catalog>.<schema>.unity_gateway_otel_spans`).

Tip

Store the trace table in a dedicated catalog or schema. Isolation prevents permissions from other catalogs or schemas from unintentionally exposing trace data. The metastore admin who creates the table becomes its owner and controls who can access it. To grant query access to other users, we recommend setting up ABAC as documented at [Permissions and access control](#permissions).

1. In the workspace sidebar, click **AI Gateway**.
2. Click **Govern** > **Traces** > **Set up tracing**.
3. Select the **catalog** and **schema** where the trace table will be created.
4. Click **Save** to create the trace table.
