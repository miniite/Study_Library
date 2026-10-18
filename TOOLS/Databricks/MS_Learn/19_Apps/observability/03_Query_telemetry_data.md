---
id: "TOOLS/Databricks/MS_Learn/19_Apps/observability/03_Query_telemetry_data"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/observability"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure telemetry for Databricks Apps - Query telemetry data

[← Enable app telemetry](<02_Enable_app_telemetry.md>) · [Add custom instrumentation →](<04_Add_custom_instrumentation.md>) · section 3/4 of [Configure telemetry for Databricks Apps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Send Databricks app traces, logs, and metrics to Unity Catalog tables over OpenTelemetry. Covers setup, instrumentation, queries, limits, and pricing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/observability](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/observability); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Useful columns for filtering and correlating telemetry data include `time`, `service_name`, `trace_id`, `span_id`, and `attributes`. The `attributes` column is a map that contains event-specific metadata such as `event.name`.

To view the full schema of any telemetry table, run:

```sql
DESCRIBE TABLE <catalog>.<schema>.otel_logs;
```

The following example queries for error-level logs from the last hour, which is useful for debugging app issues:

```sql
SELECT time, body
FROM <catalog>.<schema>.otel_logs
WHERE service_name = '<app-name>'
  AND severity_text = "ERROR"
  AND time >= current_timestamp() - INTERVAL 1 HOUR
ORDER BY time DESC
LIMIT 100;
```

### Query system events

Azure Databricks automatically captures system events in the `otel_logs` table, such as usage events for user logins and direct API requests. Query these events by filtering on the `event.name` attribute.

The following example retrieves the 100 most recent usage events for an application:

```sql
SELECT time, attributes
FROM <catalog>.<schema>.otel_logs
WHERE service_name = '<app-name>'
  AND attributes:["event.name"]::string = 'app.auth'
ORDER BY time DESC
LIMIT 100;
```
