---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/log_agent/03_Code_based_logging_with_LangChain"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/log-agent"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Log and register agents (Model Serving) - Code-based logging with LangChain

[← Infer Model Signature during logging](<02_Infer_Model_Signature_during_loggi.md>) · [Code-based logging with PyFunc →](<04_Code_based_logging_with_PyFunc.md>) · section 3/4 of [Log and register agents (Model Serving)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to create, parameterize, and log AI application agents.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/log-agent](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/log-agent); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following instructions and code sample show you how to log an agent with LangChain.

1. Create a notebook or Python file with your code. For this example, the notebook or file is named `agent.py`. The notebook or file must contain a LangChain agent, referred to here as `lc_agent`.
2. Include [mlflow.models.set\_model(lc\_agent)](https://mlflow.org/docs/latest/python_api/mlflow.models.html#mlflow.models.set_model) in the notebook or file.
3. Create a new notebook to serve as the driver notebook (called `driver.py` in this example).
4. In the driver notebook, use the following code to run `agent.py` and log the results to an MLflow model:

   ```python
   mlflow.langchain.log_model(lc_model="/path/to/agent.py", resources=list_of_databricks_resources)
   ```

   The `resources` parameter declares Databricks-managed resources needed to serve the agent, such as an AI Search index or serving endpoint that serves a foundation model. For more information, see [Implement automatic authentication passthrough](<../agent_authentication_model_serving/_index.md>).
5. Deploy the model. See [Deploy an agent for AI applications (Model Serving)](<../deploy_agent/_index.md>).
6. When the serving environment is loaded, `agent.py` is run.
7. When a serving request comes in, `lc_agent.invoke(...)` is called.

```python
import mlflow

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

# example using langchain
with mlflow.start_run():
  logged_agent_info = mlflow.langchain.log_model(
    lc_model=code_path,
    model_config=config_path, # If you specify this parameter, this configuration is used by agent code. The development_config is overwritten.
    artifact_path="agent", # This string is used as the path inside the MLflow model where artifacts are stored
    input_example=input_example, # Must be a valid input to the agent
    example_no_conversion=True, # Required
  )

print(f"MLflow Run: {logged_agent_info.run_id}")
print(f"Model URI: {logged_agent_info.model_uri}")

# To verify that the model has been logged correctly, load the agent and call `invoke`:
model = mlflow.langchain.load_model(logged_agent_info.model_uri)
model.invoke(example)
```
