---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/non_conversational_agents/10_Clean_up_resources"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/non-conversational-agents"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Non-conversational AI agents using MLflow - Clean up resources

[← Log user feedback](<09_Log_user_feedback.md>) · [overview ↑](<_index.md>) · section 10/10 of [Non-conversational AI agents using MLflow](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/10)** - Build non-conversational agents that process structured inputs and provide specific outputs without maintaining conversation state using Custom Agents.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/non-conversational-agents](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/non-conversational-agents); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

```python
import os
from mlflow import MlflowClient
from mlflow.genai.scorers import delete_scorer
from mlflow.deployments import get_deploy_client

if CLEAN_UP_RESOURCES:
    try:
        # Uncomment the lines below to delete the Model Serving endpoint:
        client = get_deploy_client("databricks")
        client.delete_endpoint(endpoint=ENDPOINT_NAME)
        # Model registered to UC
        client = MlflowClient()
        model_versions = client.search_model_versions(f"name='{REGISTERED_MODEL_NAME}'")
        for mv in model_versions:
            client.delete_model_version(name=REGISTERED_MODEL_NAME, version=mv.version)
        client.delete_registered_model(name=REGISTERED_MODEL_NAME)
        # Evaluation dataset registered to UC
        mlflow.genai.datasets.delete_dataset(eval_dataset.name)
        # Model file in workspace
        os.remove(os.path.join(os.getcwd(), "model.py"))
        # Scorers registered to MLflow experiment
        delete_scorer(name="financial_relevance_check")
        delete_scorer(name="response_schema_check")
    except Exception as e:
        print(f"Failed to clean up all resources. Error: {e}")
```

## Next steps

- Learn how to [connect your agent to tools](<../../12_Unity_Gateway/mcp_tools.md>) to extend capabilities
- Review [MLflow 3 tracing documentation](<../overview.md>) for advanced observability features
- [Production monitoring documentation](<../production_monitoring/_index.md>)

## Example notebook

#### Non-conversational AI agents using MLflow

[Get notebook](https://docs.databricks.com/notebooks/source/generative-ai/non-conversational-agent.html)
