---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/migrate_to_uc/01_Migrate_from_experiment_storage_to"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/migrate-to-uc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate existing traces to Unity Catalog - Migrate from experiment storage to Unity Catalog

[← overview](<_index.md>) · [Migrate from the legacy Unity Catalog format →](<02_Migrate_from_the_legacy_Unity_Cata.md>) · section 1/2 of [Migrate existing traces to Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Migrate MLflow traces to Unity Catalog from experiment storage, or from the legacy schema-linked UC format to the current table-prefix format.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/migrate-to-uc](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/migrate-to-uc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This migration copies traces, spans, assessments, tags, and metadata from a source MLflow experiment to Unity Catalog Delta tables. The source experiment is not modified.

Note

The migration does not copy archived or deleted traces, dataset records, labeling sessions, runs, or non-trace entities.

### Requirements

- The prerequisites for storing traces in Unity Catalog, including the required workspace previews. See  [Requirements](<../trace_unity_catalog/01_Requirements.md#requirements>).
- A [Databricks SQL warehouse](<../../18_Compute/sql_warehouse.md>) with `CAN USE` permission. The migration command runs on the cluster and does not use the warehouse; the warehouse is needed to view migrated traces in the UI.
- A Azure Databricks cluster running Databricks Runtime 15.3 or above.
- The `databricks-agents` Python package:

  ```bash
  pip install "databricks-agents>=1.10.1"
  ```
- The following permissions:

  - Read access to the source experiment.
  - `USE_CATALOG` and `USE_SCHEMA` on the destination catalog and schema.
  - `CREATE TABLE` on the destination schema. The migration also creates a `_migration_skipped` table in the same schema if any traces are skipped.
  - `MODIFY` and `SELECT` on the destination `<prefix>_otel_*` tables. `SELECT` is required because the migration reads existing rows to skip already-migrated traces. `ALL_PRIVILEGES` is not sufficient — grant `MODIFY` and `SELECT` explicitly. See [Grant permissions](<../trace_unity_catalog/02_Setup_Create_an_experiment_with_a.md#grant-permissions>).

### Step 1: Create a destination experiment

Create an MLflow experiment bound to a Unity Catalog trace location. The trace location is a three-part path (`catalog.schema.table_prefix`), and the migration writes to four Delta tables: `<prefix>_otel_spans`, `<prefix>_otel_annotations`, `<prefix>_otel_logs`, and `<prefix>_otel_metrics`.

```python
import mlflow
from mlflow.entities.trace_location import UnityCatalog

experiment = mlflow.set_experiment(
    experiment_name="/Workspace/Users/<user>/<experiment_name>",
    trace_location=UnityCatalog(
        catalog_name="<destination_catalog>",
        schema_name="<destination_schema>",
        table_prefix="<table_prefix>",
    ),
)

print(f"Destination experiment ID: {experiment.experiment_id}")
```

Save the experiment ID — you use it in Steps 2 and 3. You can ingest a few test traces to verify Unity Catalog tracing works before proceeding. See [Log traces to the Unity Catalog tables](<../trace_unity_catalog/03_Log_traces_to_the_Unity_Catalog_ta.md#log-traces-to-the-unity-catalog-tables>).

### Step 2: Switch trace logging and stop writes

Before running the migration, redirect trace logging to the new destination and stop writes to the source experiment. This ensures no traces are lost during migration.

1. Stop all writes to the source experiment. Verify that no notebooks, jobs, or deployed models are actively logging to it.
2. Replace any `set_experiment` call that points to the source experiment:

   ```python
   import mlflow

   # By experiment name
   mlflow.set_experiment(
       experiment_name="/Workspace/Users/<user>/<destination_experiment_name>",
   )

   # Or by experiment ID
   mlflow.set_experiment(experiment_id="<destination_experiment_id>")
   ```

Note

Trace location can also be configured through the `MLFLOW_EXPERIMENT_NAME` and `MLFLOW_EXPERIMENT_ID` environment variables, which are used by deployed agents, containerized services, model serving endpoint configurations, and IDE or local development setups. For details, see [Tracing overview](<../overview.md>) and [Export MLflow traces to OpenTelemetry](<../otel_export.md>).

### Step 3: Run the migration

In a Azure Databricks notebook on the cluster, run:

```python
from databricks.migrations.migrate_traces_to_uc import run

run(
    source_experiment_id="<source_experiment_id>",
    target_experiment_id="<destination_experiment_id>",
)
```

The migration is idempotent — if interrupted (for example, due to a cluster timeout), re-run the same command. It resumes from where it left off and skips already-migrated rows.

To migrate only traces created after a specific time, pass `start_time_ms` (epoch milliseconds):

```python
import time
from databricks.migrations.migrate_traces_to_uc import run

one_week_ago_ms = int((time.time() - 7 * 24 * 60 * 60) * 1000)

run(
    source_experiment_id="<source_experiment_id>",
    target_experiment_id="<destination_experiment_id>",
    start_time_ms=one_week_ago_ms,  # Only migrate traces from the last 7 days
)
```

After the migration completes, the source experiment is not modified and can be retained as a backup. If you use [production monitoring](<../production_monitoring/_index.md>), persist a SQL warehouse ID on the destination experiment before registering scorers. See [Configure a SQL warehouse for Unity Catalog traces](<../production_monitoring/_index.md>).
