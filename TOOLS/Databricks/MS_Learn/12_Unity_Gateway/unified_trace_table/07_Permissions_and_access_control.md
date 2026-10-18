---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/unified_trace_table/07_Permissions_and_access_control"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/unified-trace-table"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor all AI activity using the unified trace table - Permissions and access control

[← Trace Claude requests](<06_Trace_Claude_requests.md>) · [Limitations →](<08_Limitations.md>) · section 7/8 of [Monitor all AI activity using the unified trace table](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Monitor all AI activity across model services, MCP services, and agents using the unified trace table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/unified-trace-table](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/unified-trace-table); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Because all Unity Gateway traffic lands in one table, you manage access in one place instead of maintaining separate permissions per endpoint.

By default, only metastore admins can query the trace table. The metastore admin who created the table is its owner. To give other users query access, the table owner must grant `SELECT` on the table, `USE SCHEMA` on the schema, and `USE CATALOG` on the catalog. Without a row filter, any user with these privileges can see traces for all services in the workspace, so Databricks recommends applying an ABAC row filter policy before granting access.

### Scope access with ABAC policies

Databricks recommends [attribute-based access control (ABAC)](<../../27_Unity_Catalog/abac.md>) to give each user or team access to only the rows they should see. An ABAC row filter policy attaches a SQL function to the trace table (or its parent catalog or schema) that runs at query time. When a user runs `SELECT *`, they automatically get back only their rows, with no manual `WHERE` clause and no risk of reading another team's traces.

The following example implements a common policy: admins see all traces; endpoint owners see only their own service; everyone else sees nothing.

This example follows a convention where each service has a matching account group named `<service_name>-owners`. These groups are not created automatically. As part of setting up access, an admin must create each group and add the appropriate members, and must repeat this whenever a new endpoint is added. The filter function and policy do not change as groups are added.

1. Create the filter function. It receives a service name for each row and returns `TRUE` if the current user is allowed to see it.

   ```sql
   CREATE OR REPLACE FUNCTION <catalog>.<schema>.ai_traces_filter(svc STRING)
   RETURNS BOOLEAN
   RETURN is_account_group_member('admins')
       OR is_account_group_member(svc || '-owners');
   ```
2. Tag the `service_name` column so the policy can bind to it. ABAC policies pass columns to the filter function by governed tag.

   ```sql
   ALTER TABLE <catalog>.<schema>.<table_name>
   ALTER COLUMN service_name SET TAGS ('ai_trace_service' = '');
   ```
3. Create the row filter policy on the trace table.

   ```sql
   CREATE POLICY ai_traces_filter
   ON TABLE <catalog>.<schema>.<table_name>
   COMMENT 'Restrict trace visibility to service owners and admins'
   ROW FILTER <catalog>.<schema>.ai_traces_filter
   TO `account users`
   FOR TABLES
   MATCH COLUMNS has_tag('ai_trace_service') AS svc
   USING COLUMNS (svc);
   ```
4. Create the `<service_name>-owners` account group for each service (if it does not already exist), add its members, and grant it the privileges required to query the table: `USE CATALOG` on the catalog, `USE SCHEMA` on the schema, and `SELECT` on the table.

   ```sql
   GRANT USE CATALOG ON CATALOG <catalog> TO `customer-support-bot-owners`;
   GRANT USE SCHEMA ON SCHEMA <catalog>.<schema> TO `customer-support-bot-owners`;
   GRANT SELECT ON TABLE <catalog>.<schema>.<table_name> TO `customer-support-bot-owners`;
   ```

With this policy in place, results are automatically filtered based on who runs the query:

- A member of `customer-support-bot-owners` who runs `SELECT * FROM <table>` sees only rows where `service_name = 'customer-support-bot'`.
- A member of the `admins` group sees all rows.
- Any other user sees no rows.

When a new endpoint is added, repeat the last step: create the matching `<service_name>-owners` group and grant it `SELECT`. The policy and filter function do not change.

See [Attribute-based access control in Unity Catalog](<../../27_Unity_Catalog/abac.md>) for the full ABAC reference and [Common patterns for row filtering and column masking](<../../27_Unity_Catalog/common_patterns/_index.md>) for more row filter patterns.

### Scope access with PII redaction

Another approach to opening up access is to materialize a version of the table with PII redacted. The redacted table can carry a wider `SELECT` grant that covers more users. The tradeoff is that traces are materialized twice: once in their unredacted form in the original table, which keeps strict access requirements, and once in their redacted form in a separate table that is open to more consumers.

For a reference solution that redacts PII from OpenTelemetry traces in Unity Catalog, see [Govern and redact traces in Unity Catalog](<../../13_Develop_agents/govern_redact/_index.md>).

## Schema

Each row in the unified trace table is one OpenTelemetry span. For the full column list, attribute keys, and policy evaluation event fields, see [Unified trace table schema reference](<../unified_trace_table_reference.md>).
