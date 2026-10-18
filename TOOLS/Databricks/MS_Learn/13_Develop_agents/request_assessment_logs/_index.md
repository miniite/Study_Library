---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/request_assessment_logs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/request-assessment-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent inference tables: Request and assessment logs (deprecated)

**Learn page, split into 2 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/request-assessment-logs)

<!-- explainer:start -->
> **From Microsoft Learn** - Request logs and assessment logs for Agent Framework are deprecated. Learn how to migrate to MLflow Traces and production monitoring.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/request-assessment-logs](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/request-assessment-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

For new agents, Databricks recommends the [Agent Bricks CLI](<../agent_bricks_cli/_index.md>). The CLI deploys your agent with the [Agent Bricks agent server](<../agent_server/_index.md>) on [Agent Runtime](<../agent_runtime.md>). See [Deploy agents on Azure Databricks](<../deploy.md>). To move an existing agent from Model Serving to Databricks Apps, see [Migrate an agent from Model Serving to Databricks Apps](<../migrate_agent_to_apps/_index.md>).

Important

**Deprecation notice**: As of December 4, 2025, Databricks no longer automatically populates the `payload_request_logs` and `payload_assessment_logs` tables. These tables have been [deprecated](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/databricks-runtime-ver).

- Newly deployed agents via [agents.deploy()](<../deploy_agent/_index.md>) will no longer generate request\_logs or assessment\_logs tables.
- Legacy request\_logs and assessment\_logs tables are no longer populated. You can create your own replacement table using materialized views. See [alternative solutions for MLflow 2](#mlflow2-alternatives).
- The legacy [experimental API](<../feedback_model.md>) for logging feedback will no longer be supported for agents deployed with the latest version of databricks-agents. Use the MLflow 3 [Assessments API](<../dev_annotations/_index.md>) instead.

**Action required**:

- **Recommended**: [Upgrade to MLflow 3](#migrate-mlflow-3) to use real-time tracing, which provides unified logging with better performance.
- **Alternative**: If you must continue using MLflow 2, see [alternative solutions](#mlflow2-alternatives) to maintain access to your data.

When you deploy an agent, Databricks creates three inference tables that automatically capture requests and responses to and from your agent. These tables help you monitor performance, debug issues, and analyze user feedback.

| Inference table | Example Azure Databricks table name | Table contents |
| --- | --- | --- |
| Payload | `{catalog_name}.{schema_name}.{model_name}_payload` | Raw JSON request and response payloads |
| Payload request logs | `{catalog_name}.{schema_name}.{model_name}_payload_request_logs` | Formatted request and responses. MLflow traces. Derived from raw payload table. |
| Payload assessment logs | `{catalog_name}.{schema_name}.{model_name}_payload_assessment_logs` | Formatted feedback, as provided in the Review App, for each request Derived from raw payload table. |

- Raw JSON data enters the payload table within one hour after your agent receives a request.
- The request logs and assessment logs tables process and format data from the payload table. This takes additional time.
- You can manually extract and process data from the payload table if needed.
- Changes to the payload table (deletions or updates) don't automatically sync to the derived tables.

## Sections (read in order)

1. [What's changing? + Migrate to MLflow 3 and use real-time tracing to unify agent logs](<01_What_s_changing_Migrate_to_MLflow.md>)
2. [Alternative options to continue using MLflow 2](<02_Alternative_options_to_continue_us.md>)
