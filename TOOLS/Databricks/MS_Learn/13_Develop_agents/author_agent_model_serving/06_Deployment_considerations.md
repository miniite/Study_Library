---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/author_agent_model_serving/06_Deployment_considerations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/author-agent-model-serving"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Author an agent and deploy it on Model Serving - Deployment considerations

[← Advanced features](<05_Advanced_features.md>) · [overview ↑](<_index.md>) · section 6/6 of [Author an agent and deploy it on Model Serving](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Author an agent in Python, using Custom Agents and popular agent authoring libraries like LangGraph, PyFunc, and OpenAI. Deploy the Agent to Model Serving.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/author-agent-model-serving](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/model-serving/author-agent-model-serving); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Prepare for Databricks Model Serving

Databricks deploys [`ResponsesAgent`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.pyfunc.html#mlflow.pyfunc.ResponsesAgent)s in a distributed environment on Databricks Model Serving. This means that during a multi-turn conversation, the same serving replica might not handle all requests. Pay attention to the following implications for managing agent state:

- **Avoid local caching**: When deploying a [`ResponsesAgent`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.pyfunc.html#mlflow.pyfunc.ResponsesAgent), don't assume the same replica handles all requests in a multi-turn conversation. Reconstruct internal state using a dictionary [`ResponsesAgentRequest`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.types.html#mlflow.types.responses.ResponsesAgentRequest) schema for each turn.
- **Thread-safe state**: Design agent state to be thread-safe, preventing conflicts in multi-threaded environments.
- **Initialize state in the `predict` function**: Initialize state each time the [`predict`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.pyfunc.html#mlflow.pyfunc.ResponsesAgent.predict) function is called, not during [`ResponsesAgent`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.pyfunc.html#mlflow.pyfunc.ResponsesAgent) initialization. Storing state at the [`ResponsesAgent`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.pyfunc.html#mlflow.pyfunc.ResponsesAgent) level could leak information between conversations and cause conflicts because a single [`ResponsesAgent`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.pyfunc.html#mlflow.pyfunc.ResponsesAgent) replica could handle requests from multiple conversations.

### Parametrize code for deployment across environments

Parametrize agent code to reuse the same agent code across different environments.

Parameters are key-value pairs that you define in a Python dictionary or a `.yaml` file.

To configure the code, create a [`ModelConfig`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.models.html#mlflow.models.ModelConfig) using either a Python dictionary or a `.yaml` file. [`ModelConfig`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.models.html#mlflow.models.ModelConfig) is a set of key-value parameters that allows for flexible configuration management. For example, you can use a dictionary during development and then convert it to a `.yaml` file for production deployment and CI/CD.

An example `ModelConfig` is shown below:

```yaml
llm_parameters:
  max_tokens: 500
  temperature: 0.01
model_serving_endpoint: databricks-meta-llama-3-3-70b-instruct
vector_search_index: ml.docs.databricks_docs_index
prompt_template: 'You are a hello world bot. Respond with a reply to the user''s
  question that indicates your prompt template came from a YAML file. Your response
  must use the word "YAML" somewhere. User''s question: {question}'
prompt_template_input_vars:
  - question
```

In your agent code, you can reference a default (development) configuration from the `.yaml` file or dictionary:

```python
import mlflow
# Example for loading from a .yml file
config_file = "configs/hello_world_config.yml"
model_config = mlflow.models.ModelConfig(development_config=config_file)

# Example of using a dictionary
config_dict = {
    "prompt_template": "You are a hello world bot. Respond with a reply to the user's question that is fun and interesting to the user. User's question: {question}",
    "prompt_template_input_vars": ["question"],
    "model_serving_endpoint": "databricks-meta-llama-3-3-70b-instruct",
    "llm_parameters": {"temperature": 0.01, "max_tokens": 500},
}

model_config = mlflow.models.ModelConfig(development_config=config_dict)

# Use model_config.get() to retrieve a parameter value
# You can also use model_config.to_dict() to convert the loaded config object
# into a dictionary
value = model_config.get('sample_param')
```

Then, when logging your agent, specify the `model_config` parameter to [`log_model`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.pyfunc.html#mlflow.pyfunc.log_model) to
specify a custom set of parameters to use when loading the logged agent. See
[MLflow documentation - ModelConfig](https://www.mlflow.org/docs/latest/python_api/mlflow.models.html#mlflow.models.ModelConfig).

### Use synchronous code or call-back patterns

To ensure stability and compatibility, use synchronous code or callback-based patterns in your agent implementation.

Azure Databricks automatically manages asynchronous communication to provide optimal concurrency and performance when you deploy an agent. Introducing custom event loops or async frameworks might lead to errors like `RuntimeError: This event loop is already running and caused unpredictable behavior`.

Azure Databricks recommends avoiding asynchronous programming, such as using asyncio or creating custom event loops, when developing agents.

## Additional resources

- [Create your own agent tools](<../../12_Unity_Gateway/mcp_tools.md>).
- [Log an agent](<../log_agent/_index.md>).
- [Add traces to an agent](<../overview.md>).
- [Deploy an agent](<../deploy_agent/_index.md>).
