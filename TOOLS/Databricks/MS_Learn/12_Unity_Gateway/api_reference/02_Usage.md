---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/api_reference/02_Usage"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/api-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Foundation model REST API reference - Usage

[← Endpoints](<01_Endpoints.md>) · [Responses API →](<03_Responses_API.md>) · section 2/6 of [Foundation model REST API reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - This article provides API reference details for Databricks Foundation Model APIs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/api-reference](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/api-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Responses include a `usage` sub-message which reports the number of tokens in the request and response. The format of this sub-message is the same across all task types.

| Field | Type | Description |
| --- | --- | --- |
| `completion_tokens` | Integer | Number of generated tokens. Not included in embedding responses. |
| `prompt_tokens` | Integer | Number of tokens from the input prompt(s). |
| `total_tokens` | Integer | Number of total tokens. |
| `reasoning_tokens` | Integer | Number of the thinking tokens. It is only applicable to reasoning models. |
| `cache_read_input_tokens` | Integer | Number of input tokens read from the prompt cache. Returned as a top-level `usage` field for Databricks-hosted Claude endpoints when caching is active. |
| `cache_creation_input_tokens` | Integer | Number of input tokens written to the prompt cache. Returned as a top-level `usage` field for Databricks-hosted Claude endpoints when caching is active. |

For models like `databricks-meta-llama-3-3-70b-instruct` a user prompt is transformed using a prompt template before being passed into the model. For pay-per-token endpoints, a system prompt might also be added. `prompt_tokens` includes all text added by our server.
