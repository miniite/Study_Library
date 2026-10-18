---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/trace_unity_catalog/03_Log_traces_to_the_Unity_Catalog_ta"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/trace-unity-catalog"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Store OpenTelemetry traces in Unity Catalog - Log traces to the Unity Catalog tables

[← Setup: Create an experiment with a Unity Catalog trace location](<02_Setup_Create_an_experiment_with_a.md>) · [View traces in the UI →](<04_View_traces_in_the_UI.md>) · section 3/5 of [Store OpenTelemetry traces in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Store and manage OpenTelemetry traces in Unity Catalog tables for scalable trace data storage and querying.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/trace-unity-catalog](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/trace-unity-catalog); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After creating the tables, you can write traces to them from various sources by specifying the trace location. How you do this depends on the source of the traces.

### MLflow SDK

The Unity Catalog trace location can be specified using the [`mlflow.set_experiment`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html#mlflow.set_experiment) Python API.

```python
import mlflow

from mlflow.entities.trace_location import UnityCatalog

mlflow.set_tracking_uri("databricks")

# Specify the catalog, schema, and table prefix to use for storing Traces
catalog_name = "<UC_CATALOG_NAME>"
schema_name = "<UC_SCHEMA_NAME>"
table_prefix = "<UC_TABLE_PREFIX>"

# For existing experiments, it is not necessary to specify `trace_location`. MLflow
# retrieves the UC trace location bound to the experiment and routes traces to
# that location.
mlflow.set_experiment(
    experiment_name="...",
    trace_location=UnityCatalog(
        catalog_name=catalog_name,
        schema_name=schema_name,
        table_prefix=table_prefix,
    ),  # optional for existing experiments
)

# Create and ingest an example trace using the `@mlflow.trace` decorator
@mlflow.trace
def test(x):
    return x + 1

test(100)
```

### Model Serving endpoint

To write traces from a Azure Databricks model serving endpoint to Unity Catalog tables, you must configure a personal access token (PAT).

1. Grant a user or service principal `MODIFY` and `SELECT` access to the `spans` and `annotations` tables.
2. Ensure that traces are written using the user or service principal's credentials. If you use a [PAT](<../../23_Developers/pat/_index.md>), set the `DATABRICKS_TOKEN` environment variable in the [Databricks model serving endpoint's environment variables configuration](<../../15_Machine_learning/store_env_variable_model_serving/_index.md>). If you use [OAuth](<../../23_Developers/oauth_m2m/_index.md>) instead, set the `DATABRICKS_CLIENT_ID` and `DATABRICKS_CLIENT_SECRET` environment variables.
3. From a Databricks notebook, not from within the serving endpoint, create an experiment with a UC trace location using the [`mlflow.set_experiment`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html#mlflow.set_experiment) Python API:

```python
import mlflow

from mlflow.entities.trace_location import UnityCatalog

mlflow.set_tracking_uri("databricks")

# Specify the catalog, schema, and table prefix to use for storing Traces
catalog_name = "<UC_CATALOG_NAME>"
schema_name = "<UC_SCHEMA_NAME>"
table_prefix = "<UC_TABLE_PREFIX>"

# For existing experiments, it is not necessary to specify `trace_location`. MLflow
# retrieves the UC trace location bound to the experiment and routes traces to
# that location.
mlflow.set_experiment(
    experiment_name="...",
    trace_location=UnityCatalog(
        catalog_name=catalog_name,
        schema_name=schema_name,
        table_prefix=table_prefix,
    ),  # optional for existing experiments
)
```

1. Add the experiment ID to the [Databricks model serving endpoint's environment variables configuration](<../../15_Machine_learning/store_env_variable_model_serving/_index.md>) with `MLFLOW_EXPERIMENT_ID` as the environment variable name.

### Third-party OTel client

One benefit of storing traces in the OTel format is that you can write to the Unity Catalog tables using third-party clients that support OTel. Traces written this way appear in an MLflow experiment linked to the table as long as they have a root span. The following example shows [OpenTelemetry OTLP exporters](https://opentelemetry-python.readthedocs.io/en/latest/exporter/otlp/otlp.html).

```python
from opentelemetry.exporter.otlp.proto.http.trace_exporter import OTLPSpanExporter

# Span exporter configuration
otlp_trace_exporter = OTLPSpanExporter(
    # Databricks hosted OTLP traces collector endpoint
    endpoint="https://myworkspace.databricks.com/api/2.0/otel/v1/traces",
    headers={
        "content-type": "application/x-protobuf",
        "X-Databricks-UC-Table-Name": "<catalog>.<schema>.<table_prefix>_otel_spans",
        "Authorization": "Bearer MY_API_TOKEN"
    },
)
```

See [Export Langfuse traces to Azure Databricks](<../langfuse.md>).
