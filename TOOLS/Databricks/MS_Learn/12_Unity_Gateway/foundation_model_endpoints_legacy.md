---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/foundation_model_endpoints_legacy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/foundation-model-endpoints-legacy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Foundation model serving endpoints (legacy)

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/foundation-model-endpoints-legacy)

<!-- explainer:start -->
> **From Microsoft Learn** - Use legacy Model Serving endpoints to access external models and follow existing endpoint creation and querying workflows.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/foundation-model-endpoints-legacy](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/foundation-model-endpoints-legacy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This page describes the legacy endpoint-based Model Serving workflow. To find and query models through Unity Gateway, see [available models](<foundation_model_overview/_index.md>) and [query model services](<query_model_services.md>).

## Access foundation models hosted outside of Databricks

Foundation models created by LLM providers, such as OpenAI and Anthropic, are also accessible on Databricks using [External models](<external_models/_index.md>). These models are hosted outside of Databricks and you can create an endpoint to query them. These endpoints can be centrally governed from Azure Databricks, which streamlines the use and management of various LLM providers within your organization.

The following table presents a non-exhaustive list of supported models and corresponding [endpoint types](<external_models/_index.md>). You can use the listed model associations to help you configure an endpoint for any newly released model types as they become available with a given provider. Customers are responsible for ensuring compliance with applicable model licenses.

Note

With the rapid development of LLMs, there is no guarantee that this list is up to date at all times. New model versions from the same provider are typically supported even if they are not on the list.

| Model provider | llm/v1/completions | llm/v1/chat | llm/v1/embeddings |
| --- | --- | --- | --- |
| OpenAI\*\* | - gpt-3.5-turbo-instruct - babbage-002 - davinci-002 | - o1 - o1-mini - o1-mini-2024-09-12 - gpt-3.5-turbo - gpt-4 - gpt-4-turbo - gpt-4-turbo-2024-04 - gpt-4o - gpt-4o-2024-05-13 - gpt-4o-mini | - text-embedding-ada-002 - text-embedding-3-large - text-embedding-3-small |
| Azure OpenAI\*\* | - text-davinci-003 - gpt-35-turbo-instruct | - o1 - o1-mini - gpt-35-turbo - gpt-35-turbo-16k - gpt-4 - gpt-4-turbo - gpt-4-32k - gpt-4o - gpt-4o-mini | - text-embedding-ada-002 - text-embedding-3-large - text-embedding-3-small |
| Anthropic | - claude-1 - claude-1.3-100k - claude-2 - claude-2.1 - claude-2.0 - claude-instant-1.2 | - claude-3-5-sonnet-latest - claude-3-5-haiku-latest - claude-3-5-opus-latest - claude-3-5-sonnet-20241022 - claude-3-5-haiku-20241022 - claude-3-5-sonnet-20240620 - claude-3-haiku-20240307 - claude-3-opus-20240229 - claude-3-sonnet-20240229 |  |
| Cohere\*\* | - command - command-light | - command-r7b-12-2024 - command-r-plus-08-2024 - command-r-08-2024 - command-r-plus - command-r - command - command-light-nightly - command-light - command-nightly | - embed-english-v2.0 - embed-multilingual-v2.0 - embed-english-light-v2.0 - embed-english-v3.0 - embed-english-light-v3.0 - embed-multilingual-v3.0 - embed-multilingual-light-v3.0 |
| Model Serving | Databricks serving endpoint | Databricks serving endpoint | Databricks serving endpoint |
| Amazon Bedrock | Anthropic:   - claude-instant-v1 - claude-v2   Cohere:   - command-text-v14 - command-light-text-v14   AI21 Labs:   - j2-grande-instruct - j2-jumbo-instruct - j2-mid - j2-mid-v1 - j2-ultra - j2-ultra-v1 | Anthropic:   - claude-3-5-sonnet-20241022-v2:0 - claude-3-5-haiku-20241022-v1:0 - claude-3-opus-20240229-v1:0 - claude-3-sonnet-20240229-v1:0 - claude-3-5-sonnet-20240620-v1:0   Cohere:   - command-r-plus-v1:0 - command-r-v1:0   Amazon:   - nova-lite-v1:0 - nova-micro-v1:0 - nova-pro-v1:0 | Amazon:   - titan-embed-text-v2:0 - titan-embed-text-v1 - titan-embed-g1-text-02   Cohere:   - embed-english-v3 - embed-multilingual-v3 |
| AI21 Labs`†` | - j2-mid - j2-light - j2-ultra |  |  |
| Google Cloud Vertex AI | text-bison | - chat-bison - gemini-pro - gemini-1.0-pro - gemini-1.5-pro - gemini-1.5-flash - gemini-2.0-flash | - text-embedding-004 - text-embedding-005 - textembedding-gecko |

`**` Model provider supports fine-tuned completion and chat models. To query a fine-tuned model, populate the `name` field of the `external model` configuration with the name of your fine-tuned model.

`†` Model provider supports custom completion models.

## Create foundation model serving endpoints

To query and use foundation models in your AI applications, you must first create a model serving endpoint. Model Serving uses a unified API and UI for creating and updating foundation model serving endpoints.

- To create an endpoint that serves fine-tuned variants of foundation models made available using Foundation Model APIs provisioned throughput, see [Create your provisioned throughput endpoint using the REST API](<deploy_prov_throughput_foundation_model_apis.md#provisioned-throughput-api>).
- For creating serving endpoints that access foundation models made available using the External models offering, see [Create an external model serving endpoint](<create_foundation_model_endpoints/_index.md>).

## Query foundation model serving endpoints

After you create your serving endpoint you are able to query your foundation model. Model Serving uses a unified OpenAI-compatible API and SDK for querying foundation models. This unified experience simplifies how you experiment with and customize foundation models for production across supported clouds and providers.

See [Use foundation models](<score_foundation_models/_index.md>).
