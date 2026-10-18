---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/request_assessment_logs/01_What_s_changing_Migrate_to_MLflow"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/request-assessment-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent inference tables: Request and assessment logs (deprecated) - What's changing? + Migrate to MLflow 3 and use real-time tracing to unify agent logs

[← overview](<_index.md>) · [Alternative options to continue using MLflow 2 →](<02_Alternative_options_to_continue_us.md>) · section 1/2 of [Agent inference tables: Request and assessment logs (deprecated)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Request logs and assessment logs for Agent Framework are deprecated. Learn how to migrate to MLflow Traces and production monitoring.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/request-assessment-logs](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/request-assessment-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## What's changing?

Databricks no longer automatically populates the `payload_request_logs` and `payload_assessment_logs` tables.

**What still works**: The raw `payload` table continues to receive data from new requests.

Databricks strongly recommends migrating agent endpoints to use MLflow 3. MLflow 3 real-time tracing eliminates the need for separate `request_logs` and `assessment_logs` tables by unifying all of your agent logs in one trace location.

|  | **Legacy Observability** | **MLflow 3 Observability** |
| --- | --- | --- |
| **Data collection latency** | 1+ hours | <10s |
| **Data Organization** | Traces and user feedback (assessments) are extracted into separate Unity Catalog tables (`request_logs` and `assessment_logs`). | All your observability-related data, such as traces, feedback, and assessments, can easily be accessed in the same experiment. |
| **Feedback Collection** | Not well-supported. Uses the experimental feedback API, which puts data in the payload inference table. | MLflow 3 provides simplified APIs for running evaluation, human labeling, and managing evaluation datasets. |
| **Monitoring** | Not well-supported. Support is limited to now-deprecated legacy monitoring, which was limited to legacy built-in judges and guidelines judge, and has no custom metric support. Legacy monitoring runs on top of payload request logs, meaning that your agent responses will take 1+ hours to be evaluated. | Monitoring is natively integrated with MLflow 3, supporting any Scorer:   - Built-in scorers - Custom code scorer - Custom judges   Includes metric backfill capabilities to retroactively apply new metrics to historical traces. Traces are read from MLflow for evaluation, decreasing the latency of monitoring to 15–30 minutes. |

MLflow 3 attaches assessments to traces, then logs the traces to the MLflow tracing server together with all the payload, response, and intermediate-step logs. See [Label traces as a developer](<../dev_annotations/_index.md>) and [Core concepts for agent observability](<../core_concepts/_index.md>).

### Migration steps

1. **Upgrade to MLflow 3**: Ensure your agent uses MLflow 3.1.3 or above. Tracing will be automatically enabled when you deploy agents with MLflow 3.

```python
# Install prerequisites
%pip install mlflow>=3.1.3

# Restart Python to make sure the new packages are picked up
dbutils.library.restartPython()
```

2. **Log your agent**: Log the agent as you normally would, making sure that it requires MLflow 3.1.3 or above. Then, register the model to UC.

```python
# Log your agent
with mlflow.start_run():
    logged_agent_info = mlflow.pyfunc.log_model(
        name="my_agent",
        pip_requirements=[
            "mlflow>=3.1.3",
        ],
        ...
    )

# Register your model to UC
uc_registered_model_info = mlflow.register_model(
    model_uri=logged_agent_info.model_uri, name=UC_MODEL_NAME
)
```

3. **Deploy your agent:** Deploy the agent like you normally would. Optionally, set your MLflow experiment before deployment to control where traces are logged. If you don't do this, traces will be logged to the currently active MLflow experiment.

```python
import mlflow
from databricks import agents

# Set experiment for trace logging
mlflow.set_experiment("/path/to/your/experiment")

# Deploy with automatic tracing
deployment = agents.deploy(uc_model_name, uc_model_info.version)

# Retrieve the query endpoint URL for making API requests
deployment.query_endpoint
```

Note

MLflow 3 currently supports up to 100,000 traces per serving endpoint. If you anticipate needing higher limits, contact your Databricks account team.

See [Tracing overview](<../overview.md>) for more information.
