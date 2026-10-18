---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/external_models/15_Query_an_external_model_endpoint"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# External models - Query an external model endpoint

[← Configure AI Gateway on an endpoint](<14_Configure_AI_Gateway_on_an_endpoin.md>) · [overview ↑](<_index.md>) · section 15/15 of [External models](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 15/15)** - This article provides an overview of external models in Model Serving, its supported models and providers, and its limitations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models/](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After you create an external model endpoint, it is ready to receive traffic from users.

You can send scoring requests to the endpoint using the OpenAI client, the REST API or the MLflow Deployments SDK.

- See the standard query parameters for a scoring request in [POST /serving-endpoints/{name}/invocations](https://docs.databricks.com/api/workspace/servingendpoints/query).
- [Use foundation models](<../score_foundation_models/_index.md>)

The following example queries the `claude-2` completions model hosted by Anthropic using the OpenAI client. To use the OpenAI client, populate the `model` field with the name of the model serving endpoint that hosts the model you want to query.

This example uses a previously created endpoint, `anthropic-completions-endpoint`, configured for accessing external models from the Anthropic model provider. See how to [create external model endpoints](#endpoint).

See [Supported models](#supported) for additional models you can query and their providers.

```python
import os
import openai
from openai import OpenAI

client = OpenAI(
    api_key="dapi-your-databricks-token",
    base_url="https://example.staging.cloud.databricks.com/serving-endpoints"
)

completion = client.completions.create(
  model="anthropic-completions-endpoint",
  prompt="what is databricks",
  temperature=1.0
)
print(completion)
```

Expected output response format:

```python
{
"id": "123", # Not Required
"model": "anthropic-completions-endpoint",
"choices": [
  {
    "text": "Hello World!",
    "index": 0,
    "logprobs": null, # Not Required
    "finish_reason": "length" # Not Required
  }
],
"usage": {
  "prompt_tokens": 8,
  "total_tokens": 8
  }
}
```

### Additional query parameters

You can pass any additional parameters supported by the endpoint's provider as part of your query.

For example:

- `logit_bias` (supported by OpenAI, Cohere).
- `top_k` (supported by Anthropic, Cohere).
- `frequency_penalty` (supported by OpenAI, Cohere).
- `presence_penalty` (supported by OpenAI, Cohere).
- `stream` (supported by OpenAI, Anthropic, Cohere, Amazon Bedrock for Anthropic). This is only available for chat and completions requests.

- `tools` (supported by OpenAI, Anthropic, Amazon Bedrock for Anthropic). This is only available for chat and completions requests. This parameter allows the integration of external functionalities, including [Computer Use (beta)](https://docs.anthropic.com/en/docs/build-with-claude/computer-use) for Anthropic and Amazon Bedrock for Anthropic. See [Function calling on Azure Databricks](<../function_calling/_index.md>).

## Network connectivity configurations support for external models

Support for [Network connectivity configurations (NCCs)](<../../26_Security_compliance/serverless_network_security.md#ncc>) for external models, including Azure private link, is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To participate in the preview, contact your Databricks account team.

## Limitations

Depending on the external model you choose, your configuration might cause your data to be processed outside of the region where your data originated. See [Model Serving limits and regions](<../../15_Machine_learning/model_serving_limits.md>).

## Additional resources

- [Tutorial: Create external model endpoints to query OpenAI models](<../../15_Machine_learning/external_models_tutorial/_index.md>).
- [Use foundation models](<../score_foundation_models/_index.md>).
