---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/custom_model_serving_uc_logs/04_Step_4_Verify_and_query_telemetry"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/custom-model-serving-uc-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Persist custom model serving data to Unity Catalog - Step 4: Verify and query telemetry data

[← Step 3: Enable endpoint telemetry](<03_Step_3_Enable_endpoint_telemetry.md>) · [Limitations →](<05_Limitations.md>) · section 4/5 of [Persist custom model serving data to Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Configure endpoint telemetry for Databricks Custom Model Serving endpoints to persist logs, traces, and metrics to Unity Catalog tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/custom-model-serving-uc-logs](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/custom-model-serving-uc-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After the endpoint receives traffic, telemetry data streams to the configured Unity Catalog tables.

1. Go to **Catalog Explorer** or the **SQL Editor**.
2. Locate the table named `<prefix>_otel_logs` in your configured schema.
3. Run a query to verify data is flowing:

   ```sql
   SELECT * FROM <catalog>.<schema>.<prefix>_otel_logs
   LIMIT 10;
   ```

### Query telemetry data

The following examples show common queries.

To view the full schema of any telemetry table, run:

```sql
DESCRIBE TABLE <catalog>.<schema>.<prefix>_otel_logs;
```

Use these columns to filter and correlate telemetry data:

- `timestamp`
- `severity_text`
- `body`
- `trace_id`
- `span_id`
- `attributes` — a map that contains event-specific metadata.

### Check for errors in the last hour

```sql
SELECT
  timestamp,
  severity_text,
  body,
  attributes
FROM <catalog>.<schema>.<prefix>_otel_logs
WHERE
  severity_text = 'ERROR'
  AND timestamp > current_timestamp() - INTERVAL 1 HOUR
ORDER BY timestamp DESC;
```

## Troubleshooting

**Logs not appearing in table**: The root logging level defaults to `WARNING` to reduce overhead. To capture lower-severity logs, change the level in your model code:

```python
class MyModel(mlflow.pyfunc.PythonModel):
    def load_context(self, context):
        root = logging.getLogger()
        root.setLevel(logging.DEBUG)
        for handler in root.handlers:
            handler.setLevel(logging.DEBUG)
```
