---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/deploy_agent/02_Deploy_agents_using_deploy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/deploy-agent"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deploy an agent for AI applications (Model Serving) - Deploy agents using `deploy()`

[← Requirements](<01_Requirements.md>) · [Retrieve and delete agent deployments →](<03_Retrieve_and_delete_agent_deployme.md>) · section 2/5 of [Deploy an agent for AI applications (Model Serving)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to deploy an agent for your AI application on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/deploy-agent](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/deploy-agent); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Deploy your agent to a model serving endpoint:

```python
from databricks import agents

deployment = agents.deploy(uc_model_name, uc_model_info.version)

# Retrieve the query endpoint URL for making API requests
deployment.query_endpoint
```

When you call [deploy()](https://api-docs.databricks.com/python/databricks-agents/latest/databricks_agent_framework.html#databricks.agents.deploy), Databricks automatically sets up production infrastructure and integrates your agent with MLflow AI features by doing the following:

Warning

If you are deploying an agent from a notebook stored in a [Databricks Git folder](<../../23_Developers/repos.md>), MLflow 3 real-time tracing will not work by default.

To enable real-time tracing, set the experiment to a non-Git-associated experiment using [`mlflow.set_experiment()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html?highlight=set_experiment#mlflow.set_experiment) before running `agents.deploy()`.

The `deploy()` function performs the following actions by default:

- **Creates a model serving endpoint** to host your agent with automatic scaling and load balancing
- **Provisions secure authentication** for your agent to access underlying resources
- **Enables real-time monitoring** through MLflow experiment tracing and automated quality assessment on production traffic
- **Sets up stakeholder collaboration** using the Review App for feedback collection

For more information, see [Detailed deployment actions](#detailed-deployment-actions).

### Customize deployment

Pass additional arguments to `deploy()` to customize the deployment. For example, you can enable scale to zero for idle endpoints by passing `scale_to_zero_enabled=True`. This reduces costs but increases the time to serve initial queries.

For more parameters, see [Databricks Agents Python API](https://api-docs.databricks.com/python/databricks-agents/latest/databricks_agent_framework.html#databricks.agents.deploy).

### Update an existing deployment

When you call `deploy()` with the same Unity Catalog model name as an existing deployment, the new model version is added to the existing serving endpoint and traffic shifts to it after it is ready. The previously deployed version continues to serve requests during the rollout, so updates do not interrupt in-flight traffic.

To achieve zero-downtime deployments, do not change any configurations other than the UC model version (i.e., `endpoint_name` and model name).
