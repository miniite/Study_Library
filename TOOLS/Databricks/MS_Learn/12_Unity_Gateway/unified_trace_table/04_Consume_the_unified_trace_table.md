---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/unified_trace_table/04_Consume_the_unified_trace_table"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/unified-trace-table"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor all AI activity using the unified trace table - Consume the unified trace table

[← Unified trace table vs. inference tables](<03_Unified_trace_table_vs_inference_t.md>) · [Send client-side traces from your application →](<05_Send_client_side_traces_from_your.md>) · section 4/8 of [Monitor all AI activity using the unified trace table](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Monitor all AI activity across model services, MCP services, and agents using the unified trace table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/unified-trace-table](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/unified-trace-table); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

By default, only the metastore admin can query the trace table. Before sharing it, set up an ABAC row filter policy so each user sees only the traces they should. See [Permissions and access control](#permissions) below.

### View traces in the UI

1. In the workspace sidebar, click **AI Gateway** > **Govern** > **Traces** tab.

The Traces view provides the following controls:

- **Search:** Full-text search across the content in the current screen.
- **Time range:** Filter traces by time window (default: last 24 hours).
- **Filters:** Filter by **Service** (endpoint name), **Principal** (requester), **Service type**, **State**, or **Execution time**.
- **Columns:** Show or hide columns.
- **Warehouse:** Select the SQL warehouse used to run queries against the trace table.



### Write queries with Genie Code

[Genie Code](<../../11_Genie/genie_code.md>) is available throughout the workspace. Open Genie Code from the sidebar and ask it to write SQL queries against your trace table. Genie Code understands Unity Catalog table schemas automatically.

Example prompts:

- "Show me all rate limit errors on the customer-support-bot endpoint in the last 24 hours"
- "Which users had the longest p99 response times last week?"
- "Find all traces where the agent made more than three downstream calls"

Genie Code generates the SQL, which you can run directly in a notebook or the SQL editor.

### Query with SQL or a notebook

The table is clustered by `time`. Include this column in your `WHERE` clause for best performance.

Replace `<catalog>.<schema>.<table_name>` with your trace table path.

```sql
-- All spans for a specific trace
SELECT * FROM <catalog>.<schema>.<table_name>
WHERE trace_id = 'afdd29f3a069482f8b102380ba0fb3c8'
ORDER BY start_time_unix_nano;

-- All errors on a specific endpoint in the last 24 hours
SELECT trace_id, name, status, attributes
FROM <catalog>.<schema>.<table_name>
WHERE service_name = '<catalog>.<schema>.<model>'
  AND status.code = 'STATUS_CODE_ERROR'
  AND time >= current_timestamp() - INTERVAL 1 DAY;

-- Root spans only (one row per request), with requester and HTTP status
SELECT trace_id, name,
  attributes:`enduser.id`::string AS requester
  attributes:`http.response.status_code`::int AS status_code,
  status.code
FROM <catalog>.<schema>.<table_name>
WHERE parent_span_id IS NULL
  AND service_name = '<catalog>.<schema>.<model>';
```
