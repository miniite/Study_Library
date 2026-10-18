---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/request_assessment_logs/02_Alternative_options_to_continue_us"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/request-assessment-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent inference tables: Request and assessment logs (deprecated) - Alternative options to continue using MLflow 2

[← What's changing? + Migrate to MLflow 3 and use real-time tracing to unify agent logs](<01_What_s_changing_Migrate_to_MLflow.md>) · [overview ↑](<_index.md>) · section 2/2 of [Agent inference tables: Request and assessment logs (deprecated)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - Request logs and assessment logs for Agent Framework are deprecated. Learn how to migrate to MLflow Traces and production monitoring.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/request-assessment-logs](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/request-assessment-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

MLflow 2 alternative methods don't support endpoints with agent monitoring enabled. If you use monitoring, you must migrate to MLflow 3 and recreate your monitors as [MLflow 3 scorers](<../scorers.md#built-in-judges>).

If you can't upgrade to MLflow 3, Databricks continues to populate the raw `payload` table. However, Databricks no longer processes this data into the `payload_requests_logs` and `payload_assessment_logs` tables.

Instead, Databricks generates views over your payload tables that provide the same formatted data. You have two options to access this data. Use the provided views or create materialized views.

### Option 1: Use the provided views

The simplest method is to use the generated views `payload_request_logs_view` and `payload_assessment_logs_view` in place of the deprecated tables.

These views query the payload table to provide the same formatted data, and they work immediately with no setup required.

Optionally, rename the views to match your original table names to minimize code changes.

### Option 2: Create materialized views

The provided views (`payload_request_logs_view` and `payload_assessment_logs_view`) compute data in real-time by querying the payload table. For scenarios that require physical Delta tables, like real time monitoring, create materialized views instead.

Run the following notebook to convert your views into materialized views:

#### Create materialized views for agent inference logs

[Get notebook](https://docs.databricks.com/notebooks/source/generative-ai/materialized-views-agent-inference-logs.html)

## Frequently asked questions

### What happens to the data in my existing request logs and assessment logs?

Existing data in your inference tables will continue to be accessible. However, after December 4, 2025, no new data will be populated into `request_logs` and `assessment_logs` tables.

### Does my agent deployment break?

No, your old agent deployments continue to work, and your payload inference tables continue to be populated. However, after the deprecation dates, you won't receive data in the `request_logs` and `assessment_logs` tables. Use the provided views or migrate to MLflow 3 to maintain equivalent functionality.

If you need assistance with migration, contact your Databricks support team.

## Additional resources

- [Deploy your agent with tracing using MLflow 3](<../overview.md>)
- [Learn about MLflow 3 assessment APIs](<../dev_annotations/_index.md>)
- [Set up production monitoring for AI](<../production_monitoring/_index.md>)
