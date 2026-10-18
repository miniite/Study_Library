---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/log_agent/04_Code_based_logging_with_PyFunc"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/log-agent"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Log and register agents (Model Serving) - Code-based logging with PyFunc

[← Code-based logging with LangChain](<03_Code_based_logging_with_LangChain.md>) · [overview ↑](<_index.md>) · section 4/4 of [Log and register agents (Model Serving)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how to create, parameterize, and log AI application agents.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/log-agent](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/log-agent); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following instructions and code sample show you how to log an agent with PyFunc.

1. Create a notebook or Python file with your code. For this example, the notebook or file is named `agent.py`. The notebook or file must contain a PyFunc class, named `PyFuncClass`.
2. Include [`mlflow.models.set_model(PyFuncClass)`](https://mlflow.org/docs/latest/python_api/mlflow.models.html#mlflow.models.set_model) in the notebook or file.
3. Create a new notebook to serve as the driver notebook (called `driver.py` in this example).
4. In the driver notebook, use the following code to run `agent.py` and use [`log_model()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.pyfunc.html#mlflow.pyfunc.log_model) to log the results to an MLflow model:

   ```python
   mlflow.pyfunc.log_model(python_model="/path/to/agent.py", resources=list_of_databricks_resources)
   ```

   The `resources` parameter declares Databricks-managed resources needed to serve the agent, such as an AI Search index or serving endpoint that serves a foundation model. For more information, see [Implement automatic authentication passthrough](<../agent_authentication_model_serving/_index.md>).
5. Deploy the model. See [Deploy an agent for AI applications (Model Serving)](<../deploy_agent/_index.md>).
6. When the serving environment is loaded, `agent.py` is run.
7. When a serving request comes in, `PyFuncClass.predict(...)` is called.

```python
import mlflow
from mlflow.models.resources import (
    DatabricksServingEndpoint,
    DatabricksVectorSearchIndex,
)

code_path = "/Workspace/Users/first.last/agent.py"
config_path = "/Workspace/Users/first.last/config.yml"

# Input example used by MLflow to infer Model Signature
input_example = {
  "messages": [
    {
      "role": "user",
      "content": "What is Retrieval-augmented Generation?",
    }
  ]
}

with mlflow.start_run():
  logged_agent_info = mlflow.pyfunc.log_model(
    python_model=agent_notebook_path,
    artifact_path="agent",
    input_example=input_example,
    resources=resources_path,
    example_no_conversion=True,
    resources=[
      DatabricksServingEndpoint(endpoint_name="databricks-meta-llama-3-3-70b-instruct"),
      DatabricksVectorSearchIndex(index_name="prod.agents.databricks_docs_index"),
    ]
  )

print(f"MLflow Run: {logged_agent_info.run_id}")
print(f"Model URI: {logged_agent_info.model_uri}")

# To verify that the model has been logged correctly, load the agent and call `invoke`:
model = mlflow.pyfunc.load_model(logged_agent_info.model_uri)
model.invoke(example)
```

## Authentication for Databricks resources

Agents often need to authenticate to other resources to complete tasks. For example, a deployed agent might need to access an AI Search index to query unstructured data, or access the Prompt Registry to load dynamic prompts.

[Automatic authentication passthrough](<../agent_authentication_model_serving/_index.md>) and [on-behalf-of authentication](<../agent_authentication_model_serving/_index.md>) require configuration during agent logging.

## Register the agent to Unity Catalog

Before you deploy the agent, you must register the agent to Unity Catalog. Registering the agent packages it as a model in Unity Catalog. As a result, you can use Unity Catalog permissions for authorization for resources in the agent.

```python
import mlflow

mlflow.set_registry_uri("databricks-uc")

catalog_name = "test_catalog"
schema_name = "schema"
model_name = "agent_name"

model_name = catalog_name + "." + schema_name + "." + model_name
uc_model_info = mlflow.register_model(model_uri=logged_agent_info.model_uri, name=model_name)
```

See [`mlflow.register_model()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html#mlflow.register_model).

## Additional resources

- [Add traces to an agent](<../overview.md>).
- [Deploy an agent](<../deploy_agent/_index.md>).
