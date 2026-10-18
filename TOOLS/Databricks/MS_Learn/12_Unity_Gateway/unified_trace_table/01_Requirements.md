---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/unified_trace_table/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/unified-trace-table"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor all AI activity using the unified trace table - Requirements

[← overview](<_index.md>) · [What is the unified trace table? →](<02_What_is_the_unified_trace_table.md>) · section 1/8 of [Monitor all AI activity using the unified trace table](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Monitor all AI activity across model services, MCP services, and agents using the unified trace table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/unified-trace-table](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/unified-trace-table); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Enhanced Unity Gateway** preview enabled for your account. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).
- Unity Catalog enabled for your workspace.
- Zerobus Ingest available for your workspace. The unified trace table writes spans to Unity Catalog through Zerobus Ingest. For supported regions, see [Ingestion availability](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#ingestion).
- Metastore admin role to set up unified tracing.
- `CREATE TABLE`, `USE CATALOG`, and `USE SCHEMA` permissions in the target Unity Catalog catalog and schema.
- To query the table: `SELECT` privilege on the trace table. By default, only the metastore admin can query it. To grant access to others, see [Permissions and access control](#permissions).

To use a catalog backed by default storage, a workspace admin must also enable **Zerobus Ingest Default Storage** in **Settings > Previews**. See [Manage Databricks previews](<../../25_Administration/manage_previews.md>).
