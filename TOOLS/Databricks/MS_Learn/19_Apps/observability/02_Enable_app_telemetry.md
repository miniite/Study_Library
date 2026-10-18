---
id: "TOOLS/Databricks/MS_Learn/19_Apps/observability/02_Enable_app_telemetry"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/observability"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure telemetry for Databricks Apps - Enable app telemetry

[← Requirements](<01_Requirements.md>) · [Query telemetry data →](<03_Query_telemetry_data.md>) · section 2/4 of [Configure telemetry for Databricks Apps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Send Databricks app traces, logs, and metrics to Unity Catalog tables over OpenTelemetry. Covers setup, instrumentation, queries, limits, and pricing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/observability](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/observability); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To turn on telemetry for an app, configure a catalog and schema for the telemetry tables in the app settings.

### UI

1. Open the app details page in your Azure Databricks workspace.
2. On the **Settings** tab, locate the **App telemetry** configuration section and click **Add**.
3. Enter or browse to select a catalog and schema. Azure Databricks writes telemetry data to three tables in the selected location: `otel_metrics`, `otel_spans`, and `otel_logs`.
4. (Optional) Specify a table prefix so that tables are named `<prefix>_otel_metrics`, `<prefix>_otel_spans`, and `<prefix>_otel_logs`. Azure Databricks appends to existing tables or creates them if they don't exist.
5. Click **Save**.
6. Redeploy the app so that telemetry starts flowing to Unity Catalog.

### CLI

1. Configure telemetry using the `databricks apps update` command, specifying the full catalog, schema, and table names:

   ```bash
   databricks apps update <app-name> --json '{
     "telemetry_export_destinations": [
       {
         "unity_catalog": {
           "logs_table": "<catalog>.<schema>.<your-prefix>-otel_logs",
           "metrics_table": "<catalog>.<schema>.otel_metrics",
           "traces_table": "<catalog>.<schema>.otel_spans"
         }
       }
     ]
   }'
   ```
2. Redeploy the app so that telemetry starts flowing to Unity Catalog:

   ```bash
   databricks apps deploy <app-name>
   ```

## Verify telemetry data

The `otel_logs` table is populated automatically after redeployment. The `otel_spans` and `otel_metrics` tables are only populated after you [add custom instrumentation](#custom-instrumentation) to your app.

After you redeploy the app:

1. Visit the app URL to generate activity.
2. Wait a few seconds for the initial batch of data to appear.
3. Run the following query in Databricks SQL to confirm data is flowing:

   ```sql
   SELECT * FROM <catalog>.<schema>.otel_logs
   LIMIT 10;
   ```
