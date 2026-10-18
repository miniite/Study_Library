---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/model_serving_timeouts/04_Client_side_timeouts_Third_party_c"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/model-serving-timeouts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Debug model serving timeouts - Client-side timeouts: Third party client APIs

[← Client-side timeouts: MLflow configuration](<03_Client_side_timeouts_MLflow_config.md>) · [Other timeouts →](<05_Other_timeouts.md>) · section 4/5 of [Debug model serving timeouts](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn about the different types of model serving timeouts that might occur when using Model Serving and how to debug them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/model-serving-timeouts](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/model-serving-timeouts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Client-side timeouts typically return error messages that say ***"timed out"*** or **4xx Bad Request**. Similar to MLflow configurations, third party client APIs can cause client-side timeouts depending on their configuration. These can impact model serving endpoints that consist of pipelines that use these third party client APIs. See [custom PyFunc models](<../deploy_custom_python_code.md>) and [PyFunc custom schema agents](<../../13_Develop_agents/author_agent_model_serving/_index.md>).

Similar to the MLflow configuration debugging instructions, do the following to determine if a timeout is caused by 3rd-party client APIs used in your model pipeline:

- Test the model locally with sample inputs in a notebook.
  - If you see a ***"timed out"*** message in the notebook, adjust any relevant parameters for the third party client's timeout window.
  - Example ***"timed out"*** message: `APITimeoutError: Request timed out.`
- Test the model serving endpoint using POST requests.
  - Check the **Service Logs** for your endpoint or the inference tables if you enabled them.
    - For inference table schema details, see [Inference table schema for AI Gateway (legacy)](<../../12_Unity_Gateway/inference_tables_serving_endpoints/_index.md>).

### OpenAI client example

When you establish an [OpenAI client](https://github.com/openai/openai-python), you can configure the `timeout` parameter to change the maximum time before a request times out on the client-side. The default and maximum timeout for an OpenAI client is [10 minutes](https://community.openai.com/t/is-it-still-supported-to-set-a-request-timeout-for-request/1078461/3).

The following example highlights how to configure a 3rd-party client APIs timeout.

```python
%pip install openai==1.54.0
dbutils.library.restartPython()

from openai import OpenAI
import os

# How to get your Databricks token: https://docs.databricks.com/en/dev-tools/auth/pat.html
DATABRICKS_TOKEN = os.environ.get('DATABRICKS_TOKEN')
client = OpenAI(
    timeout=10, # Number of seconds before client times out
    api_key=DATABRICKS_TOKEN,
    base_url="<WORKSPACE_URL>/serving-endpoints"
)

chat_completion = client.chat.completions.create(
    messages=[
        {
            "role": "system",
            "content": "You are an AI assistant"
        },
        {
            "role": "user",
            "content": "Tell me about Large Language Models."
        }
    ],
    model="model_name",
    max_tokens=256
)
```

Note

For the OpenAI client, you can get around the maximum timeout window by enabling [streaming](https://cookbook.openai.com/examples/how_to_stream_completions).
