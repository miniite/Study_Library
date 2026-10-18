---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/external_models_tutorial/03_Step_3_Send_requests_to_an_externa"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Create external model endpoints to query OpenAI models - Step 3: Send requests to an external model endpoint

[← Step 2: Create and manage an external model endpoint](<02_Step_2_Create_and_manage_an_extern.md>) · [Step 4: Compare models from a different provider →](<04_Step_4_Compare_models_from_a_diffe.md>) · section 3/4 of [Tutorial: Create external model endpoints to query OpenAI models](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - This tutorial provides step-by-step instructions for configuring and querying an external model endpoint that serves OpenAI models.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models-tutorial](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks recommends querying external model endpoints using the OpenAI client. Model Serving exposes a unified, OpenAI-compatible API across providers, so the same client code works whether the underlying model is from OpenAI, Anthropic, Cohere, Amazon Bedrock, Google Cloud Vertex AI, or a custom provider.

Install the OpenAI client on your compute:

```sh
%pip install openai
```

The following sends a chat completions request to an endpoint that serves an OpenAI chat model. Replace the `base_url` value with your Azure Databricks workspace URL, and provide [an Azure Databricks personal access token](<../../23_Developers/pat/_index.md>) for `api_key`. Set the `model` parameter to the name of your model serving endpoint.

```python
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.environ.get("DATABRICKS_TOKEN"),
    base_url="https://<workspace-name>.cloud.databricks.com/serving-endpoints"
)

response = client.chat.completions.create(
    model="openai-chat-endpoint",
    messages=[
        {"role": "system", "content": "You are a helpful assistant."},
        {"role": "user", "content": "What is the capital of France?"}
    ],
    max_tokens=128,
    temperature=0.1,
)
print(response.choices[0].message.content)
```

To send a completions request to an endpoint configured for the `llm/v1/completions` task, use `client.completions.create()`:

```python
response = client.completions.create(
    model="openai-completions-endpoint",
    prompt="What is the capital of France?",
    max_tokens=10,
    temperature=0.1,
    n=2,
)
print(response)
```

To send an embeddings request to an endpoint configured for the `llm/v1/embeddings` task, use `client.embeddings.create()`:

```python
response = client.embeddings.create(
    model="openai-embeddings-endpoint",
    input="Databricks is a unified analytics platform.",
)
print(response.data[0].embedding)
```

If you run the OpenAI client from inside an Azure Databricks notebook, you can use the `databricks-openai` helper, which automatically configures authentication and the workspace base URL. See [Use foundation models](<../../12_Unity_Gateway/score_foundation_models/_index.md>) for details.
