---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/unified_trace_table/02_What_is_the_unified_trace_table"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/unified-trace-table"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor all AI activity using the unified trace table - What is the unified trace table?

[← Requirements](<01_Requirements.md>) · [Unified trace table vs. inference tables →](<03_Unified_trace_table_vs_inference_t.md>) · section 2/8 of [Monitor all AI activity using the unified trace table](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Monitor all AI activity across model services, MCP services, and agents using the unified trace table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/unified-trace-table](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/unified-trace-table); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The unified trace table captures every request and response across all Unity Gateway services into one Unity Catalog table in OpenTelemetry ("OTel") format. It provides three advantages over inference tables:

- **Complete.** All activity across every service lands in one place, with no per-endpoint setup required.
- **Enforceable.** A metastore admin creates the table once, and logging is applied across all services with no blind spots from services that have logging disabled.
- **Open.** Built on the OpenTelemetry standard, so any tool can consume the data directly without custom post-processing.

Common uses:

- **Debugging:** Filter by `trace_id` to replay every step of a failed agent run. Filter by `service_name` and `status.code` to find all errors on a specific endpoint.
- **Analytics for AI usage:** Use AI functions to analyze interactions with LLMs (including coding assistants) to capture patterns across callers and understand the value AI provides in your org.
- **Reduce token usage:** Use AI functions to analyze common error patterns in calls to LLMs or MCPs and understand how to improve the effectiveness of agents and coding assistants.
- **Security and compliance:** Every span records the requester identity, endpoint name, and full request payload, so you can feed it into your security tooling for threat detection and investigation.
- **Auditability:** Review AI activity for a user, endpoint, or time range.

Note

Trace delivery is best-effort (see [Limitations](#limitations)), so the unified trace table complements rather than replaces the Azure Databricks audit logs. Continue to use audit logs as the system of record for compliance.
