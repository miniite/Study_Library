---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/unified_trace_table/08_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/unified-trace-table"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor all AI activity using the unified trace table - Limitations

[← Permissions and access control](<07_Permissions_and_access_control.md>) · [overview ↑](<_index.md>) · section 8/8 of [Monitor all AI activity using the unified trace table](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Monitor all AI activity across model services, MCP services, and agents using the unified trace table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/unified-trace-table](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/unified-trace-table); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- The maximum attribute size that is logged is 3 MiB (3,145,728 bytes). Attributes that exceed this are truncated. The span is marked with `databricks.trace.payload_truncated` and its `dropped_attributes_count` is incremented.
- Trace log delivery is best-effort. Most traces will arrive within seconds, however for new tables, traces may take up to an hour to arrive.
- Trace logs are not guaranteed for 401, 403, 429, or 500 errors.
- The trace table may stop receiving logs or become corrupted if you change the table schema, rename the table, or delete the table.
- Databricks does not manage the lifecycle of the trace table; without a retention policy, it grows indefinitely. To delete rows automatically after a set period, enable [auto time-to-live (Auto-TTL)](<../../21_Tables/auto_ttl/_index.md>) on the table, which runs `DELETE` and `VACUUM` in the background. To manage retention yourself, schedule a periodic `DELETE` to remove expired rows, followed by `VACUUM` to reclaim their storage. Running `VACUUM` alone only removes files that are already unreferenced; it does not delete any rows. Define a retention policy before enabling tracing in production.
- By default, only metastore admins can query the trace table. A metastore admin must configure ABAC row filter policies and grant `SELECT`, `USE SCHEMA`, and `USE CATALOG` before endpoint creators or security teams can access their own traces.
