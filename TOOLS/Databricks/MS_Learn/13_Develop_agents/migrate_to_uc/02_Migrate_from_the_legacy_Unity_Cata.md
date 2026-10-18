---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/migrate_to_uc/02_Migrate_from_the_legacy_Unity_Cata"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/migrate-to-uc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate existing traces to Unity Catalog - Migrate from the legacy Unity Catalog format

[← Migrate from experiment storage to Unity Catalog](<01_Migrate_from_experiment_storage_to.md>) · [overview ↑](<_index.md>) · section 2/2 of [Migrate existing traces to Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - Migrate MLflow traces to Unity Catalog from experiment storage, or from the legacy schema-linked UC format to the current table-prefix format.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/migrate-to-uc](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/migrate-to-uc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you configured Unity Catalog trace storage using the older schema-linked format, your traces are stored in fixed-name tables like `mlflow_experiment_trace_otel_spans` and `mlflow_experiment_trace_otel_logs`. This migration copies spans and annotations to the current table-prefix format using Spark SQL.

**How to identify if you need this migration**: check whether your Unity Catalog schema contains tables named `mlflow_experiment_trace_otel_spans` and `mlflow_experiment_trace_otel_logs`. If it does, your experiment uses the older schema-linked format and is a candidate for migration.

The two formats differ as follows:

- **Schema-linked** (older format): the experiment's trace destination is a two-part path (`catalog.schema`). Trace data lives in fixed-name tables. Tags, assessments, and metadata are stored as log events in the logs table.
- **Table-prefix** (current format): the trace destination is a three-part path (`catalog.schema.table_prefix`). Trace data lives in prefix-namespaced tables. Annotations have a dedicated table.

### Requirements

Same shared prerequisites as the first migration path (UC setup, SQL warehouse, DBR 15.3+, and `databricks-agents` package). See [the first path's requirements](#requirements) for the full list. Additionally:

- On the **source**: `USE_CATALOG`, `USE_SCHEMA`, and `SELECT` on the source catalog, schema, and `mlflow_experiment_trace_otel_*` tables.
- On the **destination**: `USE_CATALOG`, `USE_SCHEMA`, `MODIFY`, and `SELECT` on the destination catalog, schema, and `<table_prefix>_otel_*` tables. `SELECT` is required because the migration reads existing rows to skip already-migrated data.
- `CREATE TABLE` on the **destination** schema.

### Step 1: Create a destination experiment

Create an experiment linked to a Unity Catalog table-prefix location. For full setup details, see [Create an experiment with a Unity Catalog trace location](<../trace_unity_catalog/_index.md>).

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

print(f"Experiment ID: {experiment.experiment_id}")
```

Save the experiment ID. Use it to configure your notebooks, jobs, or deployed models to log traces to the new destination.

### Step 2: Switch trace logging and stop writes

Update your notebooks, jobs, or deployed models to log traces to the destination experiment created in Step 1.

Important

Stop all writes to the source experiment before running the migration. Any traces written to the source tables during migration might not be copied. Verify that no notebooks, jobs, or deployed models are actively logging traces to the source experiment.

If you want to do a dry run first, you can skip this step and run the migration without switching your production workloads.

### Step 3: Run the migration

In a Azure Databricks notebook on the cluster, run:

```python
from databricks.migrations.v1_to_v2 import V1ToV2SqlMigration

migration = V1ToV2SqlMigration(
    v1_source_schema="<source_catalog>.<source_schema>",
    v2_destination_prefix="<destination_catalog>.<destination_schema>.<table_prefix>",
)
migration.run()
```

Replace the placeholders:

- `<source_catalog>.<source_schema>`: the Unity Catalog catalog and schema where your source trace tables are stored.
- `<destination_catalog>.<destination_schema>.<table_prefix>`: the Unity Catalog catalog, schema, and table prefix for the destination. This must match the location configured in Step 1.

The migration is idempotent — if it fails partway through, re-run it. Already-migrated rows are skipped automatically.

After the migration completes, the source tables are not modified and can be retained as a backup. If you use [production monitoring](<../production_monitoring/_index.md>), persist a SQL warehouse ID on the destination experiment before registering scorers. See [Configure a SQL warehouse for Unity Catalog traces](<../production_monitoring/_index.md>).

## Additional resources

- [Store OpenTelemetry traces in Unity Catalog](<../trace_unity_catalog/_index.md>) — Configure a new experiment with a Unity Catalog trace location.
- [Automatic tracing and integrations](<../automatic_tracing/_index.md>) — Instrument agents and route traces to Unity Catalog in production.
- [Set up production monitoring](<../production_monitoring/_index.md>) — Run scorers against traces stored in Unity Catalog.
