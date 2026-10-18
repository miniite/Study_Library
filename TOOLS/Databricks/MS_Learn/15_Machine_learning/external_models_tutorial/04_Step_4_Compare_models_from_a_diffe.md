---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/external_models_tutorial/04_Step_4_Compare_models_from_a_diffe"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Create external model endpoints to query OpenAI models - Step 4: Compare models from a different provider

[← Step 3: Send requests to an external model endpoint](<03_Step_3_Send_requests_to_an_externa.md>) · [overview ↑](<_index.md>) · section 4/4 of [Tutorial: Create external model endpoints to query OpenAI models](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - This tutorial provides step-by-step instructions for configuring and querying an external model endpoint that serves OpenAI models.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models-tutorial](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Model serving supports many external model providers including Open AI, Anthropic, Cohere, Amazon Bedrock, Google Cloud Vertex AI, and more. You can compare LLMs across providers, helping you optimize the accuracy, speed, and cost of your applications using the [AI Playground](<../../12_Unity_Gateway/score_foundation_models/_index.md>).

The following example creates an endpoint for Anthropic `claude-2` and compares its response to a question that uses OpenAI `gpt-3.5-turbo-instruct`. Both responses have the same standard format, which makes them easy to compare.

### Create an endpoint for Anthropic claude-2

```python
import mlflow.deployments

client = mlflow.deployments.get_deploy_client("databricks")

client.create_endpoint(
    name="anthropic-completions-endpoint",
    config={
        "served_entities": [
            {
                "name": "claude-completions",
                "external_model": {
                    "name": "claude-2",
                    "provider": "anthropic",
                    "task": "llm/v1/completions",
                    "anthropic_config": {
                        "anthropic_api_key": "{{secrets/my_anthropic_secret_scope/anthropic_api_key}}"
                    },
                },
            }
        ],
    },
)
```

### Compare the responses from each endpoint

Because all external model endpoints expose an OpenAI-compatible API, you can query both endpoints with the same OpenAI client by switching the `model` parameter to the corresponding endpoint name.

```python
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.environ.get("DATABRICKS_TOKEN"),
    base_url="https://<workspace-name>.cloud.databricks.com/serving-endpoints"
)

prompt = "How is Pi calculated? Be very concise."

openai_response = client.completions.create(
    model="openai-completions-endpoint",
    prompt=prompt,
)
anthropic_response = client.completions.create(
    model="anthropic-completions-endpoint",
    prompt=prompt,
)

print("OpenAI:", openai_response.choices[0].text)
print("Anthropic:", anthropic_response.choices[0].text)
```

## Additional resources

- [External models](<../../12_Unity_Gateway/external_models/_index.md>)
- [AI governance with Unity Gateway](<../../28_AI_governance/ai_gateway.md>)
- [Configure governance on model serving endpoints (legacy)](<../../12_Unity_Gateway/configure_ai_gateway_endpoints/_index.md>)
- [Use foundation models](<../../12_Unity_Gateway/score_foundation_models/_index.md>)
