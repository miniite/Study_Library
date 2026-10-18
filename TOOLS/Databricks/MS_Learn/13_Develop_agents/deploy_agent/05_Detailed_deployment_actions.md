---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/deploy_agent/05_Detailed_deployment_actions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/deploy-agent"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deploy an agent for AI applications (Model Serving) - Detailed deployment actions

[← Networking for agent deployments](<04_Networking_for_agent_deployments.md>) · [overview ↑](<_index.md>) · section 5/5 of [Deploy an agent for AI applications (Model Serving)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to deploy an agent for your AI application on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/deploy-agent](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/deploy-agent); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following table lists detailed deployment actions that result from a `deploy()` call. Deployments can take up to 15 minutes to complete.

### MLflow 3

| `deploy()` action | Description |
| --- | --- |
| **Create model serving endpoint** | Creates a scalable REST API endpoint that serves your agent to user-facing applications with automatic load balancing. |
| **Provision secure authentication** | Automatically provides short-lived credentials that allow your agent to access [Databricks-managed resources](<../agent_authentication_model_serving/_index.md>) (AI Search indexes, Unity Catalog functions, etc.) with minimum required permissions. Databricks verifies that the endpoint owner has the necessary permissions before issuing credentials, preventing unauthorized access. For non-Databricks resources, pass environment variables with secrets to `deploy()`. See [Configure access to resources from model serving endpoints](<../../15_Machine_learning/store_env_variable_model_serving/_index.md>). |
| **Enable Review App** | Provides a web interface where stakeholders can interact with your agent and provide feedback. See [Enable experts and collaborators to label traces](<../label_existing_traces/_index.md>). |
| **Enable real-time tracing** | Logs all agent interactions to an MLflow experiment in real time, providing immediate visibility for monitoring and debugging.   - Traces from your endpoint write to the currently active MLflow experiment (set with [`mlflow.set_experiment()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html?highlight=set_experiment#mlflow.set_experiment)) - All agents in the endpoint share the same experiment for trace storage - Traces also write to inference tables for longer-term storage |
| **Enable production monitoring (beta)** | Configures automated quality evaluation that runs scorers on production traffic. See [production monitoring](<../production_monitoring/_index.md>). |
| **Enable inference tables** | Creates tables that log request inputs and responses for auditing and analysis.   - **Warning:** Request logs and assessment logs are deprecated and will be removed in a future release. Use MLflow 3 real-time tracing instead. See [request logs and assessment logs deprecation](<../request_assessment_logs/_index.md>) for migration guidance. - All agents use [AI Gateway inference tables](<../../12_Unity_Gateway/inference_tables_serving_endpoints/_index.md>) for logging - Streaming responses only log fields compatible with `ResponsesAgent`, `ChatAgent`, and `ChatCompletion` schemas |
| **Log REST API requests and Review App feedback** | Logs API requests and feedback to an inference table. **Warning:** The [feedback model](<../feedback_model.md>) is deprecated and will be removed in a future release. Upgrade to MLflow 3 and use the `log_feedback` API instead. See [Collect feedback and build datasets](<../human_feedback.md>).   - Create a feedback model to accept and log feedback from the Review App. - This model is served in the same CPU model serving endpoint as your deployed agent. |

### MLflow 2

| `deploy()` action | Description |
| --- | --- |
| **Create model serving endpoint** | Creates a scalable REST API endpoint that serves your agent to user-facing applications with automatic load balancing. |
| **Provision secure authentication** | Automatically provides short-lived credentials that allow your agent to access [Databricks-managed resources](<../agent_authentication_model_serving/_index.md>) (AI Search indexes, Unity Catalog functions, etc.) with minimum required permissions. Databricks verifies that the endpoint owner has the necessary permissions before issuing credentials, preventing unauthorized access. For non-Databricks resources, pass environment variables with secrets to `deploy()`. See [Configure access to resources from model serving endpoints](<../../15_Machine_learning/store_env_variable_model_serving/_index.md>). |
| **Enable Review App** | Provides a web interface where stakeholders can interact with your agent and provide feedback. See [Enable experts and collaborators to label traces](<../label_existing_traces/_index.md>). |
| **Enable inference tables** | Creates tables that log request inputs and responses for auditing and analysis. **Warning:** Request logs and assessment logs are deprecated and will be removed in a future release. See [request logs and assessment logs deprecation](<../request_assessment_logs/_index.md>) for migration guidance.   - All agents use [AI Gateway inference tables](<../../12_Unity_Gateway/inference_tables_serving_endpoints/_index.md>) for logging - [Deprecated agent schemas](<../agent_legacy_schema/_index.md>) (deployed with `databricks-agents<1.4.0`) use [standard inference tables](https://learn.microsoft.com/en-us/azure/databricks/archive/machine-learning/inference-tables) - Streaming responses only log fields compatible with `ResponsesAgent`, `ChatAgent`, and `ChatCompletion` schemas. |
| **Log REST API requests and Review App feedback (deprecated)** | Logs API requests and feedback to an inference table. **Warning:** The [feedback model](<../feedback_model.md>) is deprecated and will be removed in a future release. Upgrade to MLflow 3 and use the `log_feedback` API instead. See [Collect feedback and build datasets](<../human_feedback.md>).   - Create a feedback model to accept and log feedback from the Review App. - This model is served in the same CPU model serving endpoint as your deployed agent. |

## Additional resources

- [Query a legacy agent on Model Serving](<../query_llms/_index.md>)
- [Tracing overview](<../overview.md>)
- [Evaluate and improve](<../eval_monitor.md>)
