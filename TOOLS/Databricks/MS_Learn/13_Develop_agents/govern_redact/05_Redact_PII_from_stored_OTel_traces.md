---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/govern_redact/05_Redact_PII_from_stored_OTel_traces"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/govern-redact"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Govern and redact traces in Unity Catalog - Redact PII from stored OTel traces - Deploy the solution

[← Redact PII from stored OTel traces - Download the assets](<04_Redact_PII_from_stored_OTel_traces.md>) · [Redact PII from stored OTel traces - Deployment parameters →](<06_Redact_PII_from_stored_OTel_traces.md>) · section 5/13 of [Govern and redact traces in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/13)** - Apply UC governance to trace data and redact PII client-side before export or server-side from stored OTel spans using AI Functions and Lakeflow Pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/govern-redact](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/govern-redact); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

#### Guided notebook (recommended)

For a step-by-step deployment directly in your workspace:

1. Import [deploy\_notebook.py](https://learn.microsoft.com/en-us/azure/databricks/_extras/documents/otel-pii-redaction/deploy_notebook.py) into your workspace along with the other downloaded assets. See [Azure Databricks Git folders](<../../23_Developers/repos.md>).
2. Open `deploy_notebook.py` in your workspace.
3. Fill in the widget parameters at the top: catalog, source schema, target schema, and table prefix.
4. Click **Run all**. Each step validates before proceeding.

This approach uses the Databricks Python SDK (no CLI required), is safe to re-run, and provides interactive feedback at each step.

#### CLI

Run the deployment script with your workspace details:

```bash
./deploy.sh <WORKSPACE_HOST> <CATALOG> <SOURCE_SCHEMA> <TARGET_SCHEMA> <TABLE_PREFIX>
```

For example:

```bash
./deploy.sh https://my-workspace.cloud.databricks.com my_catalog traces_raw traces_redacted my_app
```

The script uploads the pipeline SQL, creates the target schema, creates and triggers the pipeline, and configures auto-TTL on the raw tables if `retention_days` is set. After the pipeline completes, run `unified_view.sql` to create the unified trace view.

#### Manual

1. **Create the target schema.** Run the statements in `setup_schema_and_grants.sql`.
2. **Upload the pipeline SQL.** Import `pii_redaction_pipeline.sql` into your workspace.
3. **Create the pipeline.** Use `pipeline_config.json` as a template and replace the `<PLACEHOLDER>` values.
4. **Trigger a pipeline run.** Use the UI or run `databricks pipelines start-update <PIPELINE_ID>`.
5. **Create the unified view.** Run `unified_view.sql` after the first pipeline run.
6. **Configure retention.** Enable [auto time-to-live](<../../21_Tables/auto_ttl/_index.md>) on the raw tables.
