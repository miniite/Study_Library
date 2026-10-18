---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/enrich_traces/02_Add_context_to_traces"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/enrich-traces"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enrich traces: tags, context, and feedback - Add context to traces

[← Requirements + Tags and metadata](<01_Requirements_Tags_and_metadata.md>) · [Collect user feedback →](<03_Collect_user_feedback.md>) · section 2/4 of [Enrich traces: tags, context, and feedback](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Attach tags, metadata, and context to MLflow traces, and collect end-user feedback as assessments — enriching traces for search, debugging, and quality monitoring.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/enrich-traces](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/enrich-traces); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Context links traces to users, sessions, deployments, and code — enabling multi-turn conversation
grouping, user cohort analysis, and environment-specific debugging.

Call `mlflow.update_current_trace` inside your traced agent logic to attach context:

```python
import mlflow

mlflow.update_current_trace(
    metadata={
        "mlflow.trace.user": user_id,
        "mlflow.trace.session": session_id,
    },
    tags={
        "query_category": "chat",
    },
)
```

After logging, access context via `mlflow.search_traces()` (the `metadata` and `tags` columns
in the returned DataFrame), or directly on `Trace` objects via
[`Trace.info.trace_metadata`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.entities.html#mlflow.entities.TraceInfo.trace_metadata)
and [`Trace.info.tags`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.entities.html#mlflow.entities.TraceInfo.tags).

See [Enrich traces: tags, context, and feedback](<_index.md>) for a complete worked example.

### Standard context fields

MLflow defines standardized metadata fields for the most common context types. When you use
them, the UI automatically enables filtering and grouping by those fields.

| Context type | MLflow field | Use cases |
| --- | --- | --- |
| User ID | `mlflow.trace.user` | Associate traces with specific users for personalization, cohort analysis, and user-specific debugging |
| Session ID | `mlflow.trace.session` | Group traces from multi-turn conversations to analyze the full conversational flow |
| Client request ID | [`client_request_id` on `TraceInfo`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.entities.html#mlflow.entities.TraceInfo) | Link traces to upstream API calls for end-to-end debugging |
| Environment / version | `mlflow.source.type` + custom metadata | Track deployment context across environments and agent versions |
| Custom fields | (your metadata keys) | Any agent-specific context: deployment ID, region, feature flags |

### Auto-populated fields

MLflow automatically sets several metadata fields from your execution environment. You can
override any of them with `mlflow.update_current_trace` when the default detection does not meet
your requirements.

| Metadata field | Description | Auto-set from |
| --- | --- | --- |
| `mlflow.source.name` | Entry point or script name | Python filename; Databricks notebook name |
| `mlflow.source.git.commit` | Git commit hash | Current git repo |
| `mlflow.source.git.branch` | Git branch name | Current git repo |
| `mlflow.source.git.repoURL` | Git repo URL | Current git repo |
| `mlflow.source.type` | Execution environment | `NOTEBOOK` (Jupyter/Databricks), `LOCAL` (Python script), `UNKNOWN` otherwise |
| `mlflow.sourceRun` | Source run ID | Active MLflow run |
| `metadata.mlflow.modelId` | MLflow LoggedModel ID | `MLFLOW_ACTIVE_MODEL_ID` env var or [`mlflow.set_active_model()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html#mlflow.set_active_model) |

For deployment metadata like environment and version, pull values from environment variables
rather than hard-coding them:

```python
import mlflow
import os

mlflow.update_current_trace(
    metadata={
        "mlflow.source.type": os.getenv("APP_ENVIRONMENT", "development"),
    }
)
```

### Best practices

1. **Consistent ID formats** — Use standardized formats for user and session IDs across your agent.
2. **Session boundaries** — Define clear rules for when sessions start and end.
3. **Environment variables** — Populate metadata from environment variables rather than
   hard-coding values.
4. **Combine context types** — Track user, session, and environment context together.
5. **Regular analysis** — Set up dashboards to monitor user behavior, session patterns, and
   version performance.
6. **Override defaults thoughtfully** — Only override automatically populated metadata when the
   auto-detected value does not fit your deployment.

---
