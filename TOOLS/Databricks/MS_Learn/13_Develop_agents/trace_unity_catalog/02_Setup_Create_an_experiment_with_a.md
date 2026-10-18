---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/trace_unity_catalog/02_Setup_Create_an_experiment_with_a"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/trace-unity-catalog"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Store OpenTelemetry traces in Unity Catalog - Setup: Create an experiment with a Unity Catalog trace location

[← Requirements](<01_Requirements.md>) · [Log traces to the Unity Catalog tables →](<03_Log_traces_to_the_Unity_Catalog_ta.md>) · section 2/5 of [Store OpenTelemetry traces in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Store and manage OpenTelemetry traces in Unity Catalog tables for scalable trace data storage and querying.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/trace-unity-catalog](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/trace-unity-catalog); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The catalog and schema that store the traces must exist before you create the experiment. Binding an experiment to a Unity Catalog trace location does not create them. If the schema does not exist yet, create it first. You need `USE CATALOG` on the catalog and `CREATE SCHEMA` on it.

```sql
CREATE SCHEMA IF NOT EXISTS <catalog_name>.<schema_name>;
```

Then run the following code to create and bind an experiment to a Unity Catalog trace location:

```python
# Example values for the placeholders below:
# MLFLOW_TRACING_SQL_WAREHOUSE_ID: "abc123def456" (found in SQL warehouse URL)
# experiment_name: "/Users/user@company.com/traces"
# catalog_name: "main" or "my_catalog"
# schema_name: "mlflow_traces" or "production_traces"
# table_prefix: "my_otel"

import os
import mlflow
from mlflow.entities.trace_location import UnityCatalog

mlflow.set_tracking_uri("databricks")

# Specify the ID of a SQL warehouse you have access to.
os.environ["MLFLOW_TRACING_SQL_WAREHOUSE_ID"] = "<SQL_WAREHOUSE_ID>"
# Specify the name of the MLflow Experiment to use for viewing traces in the UI.
experiment_name = "<MLFLOW_EXPERIMENT_NAME>"
# Specify the name of the Catalog to use for storing traces.
catalog_name = "<UC_CATALOG_NAME>"
# Specify the name of the Schema to use for storing traces.
schema_name = "<UC_SCHEMA_NAME>"
# Specify the name of the prefix appended to every table storing trace data.
table_prefix = "<UC_TABLE_PREFIX>"

# mlflow.set_experiment is an upsert operation
experiment = mlflow.set_experiment(
    experiment_name=experiment_name,
    trace_location=UnityCatalog(
        catalog_name=catalog_name,
        schema_name=schema_name,
        table_prefix=table_prefix,  # defaults to experiment id if not provided
    ),
)

print(f"Experiment ID: {experiment.experiment_id}")
print(experiment.trace_location.full_otel_spans_table_name)
```

You can also use [`mlflow.create_experiment`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html#mlflow.create_experiment) with the same `trace_location` parameter. Unlike `set_experiment`, `create_experiment` does not set the active experiment, so you must call `set_experiment` afterward in order to ensure that traces are routed to the correct location:

```python
experiment_id = mlflow.create_experiment(
    name=experiment_name,
    trace_location=UnityCatalog(
        catalog_name=catalog_name,
        schema_name=schema_name,
        table_prefix=table_prefix,
    ),
)

# trace_location is optional here since
# the experiment is already bound to the UC trace location above.
experiment = mlflow.set_experiment(experiment_id=experiment_id)

print(f"Experiment ID: {experiment.experiment_id}")
print(experiment.trace_location.full_otel_spans_table_name)
```

Warning

If the schema does not exist when you call `create_experiment` with a `trace_location`, MLflow creates the experiment but the trace-location link fails, and the call raises an error. The experiment is left behind with no trace location bound to it. Create the schema first (see the step above), then delete the leftover experiment and call `create_experiment` again. `set_experiment` is an upsert, so once the schema exists you can rerun it against the same experiment name without cleanup.

Once you bind an experiment to a UC trace location, you cannot reassign the experiment to a different UC trace location. However, multiple experiments can share the same UC trace location.

### Verify tables

After running the setup code, four new Unity Catalog tables appear in the schema in the Catalog Explorer UI:

- `<table_prefix>_otel_annotations`
- `<table_prefix>_otel_logs`
- `<table_prefix>_otel_metrics`
- `<table_prefix>_otel_spans`

## Grant permissions

A Databricks user or service principal needs the following [Unity Catalog privileges](<../../27_Unity_Catalog/manage_privileges/_index.md>) to write or read MLflow traces from the Unity Catalog tables:

1. **USE\_CATALOG** on the catalog.
2. **USE\_SCHEMA** on the schema.
3. **MODIFY** and **SELECT** on each of the `<table_prefix>_<type>` tables.

Note

`ALL_PRIVILEGES` is not sufficient for accessing Unity Catalog trace tables. You must explicitly grant **MODIFY** and **SELECT**.

When authoring a Databricks app that writes traces, add these tables as app resources to ensure the app has the necessary privileges. For setup instructions, see [Store MLflow traces in Unity Catalog](<../../19_Apps/mlflow.md#uc-traces>).
