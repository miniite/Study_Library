---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/api_reference/06_Completions_API"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/api-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Foundation model REST API reference - Completions API

[← Embeddings API](<05_Embeddings_API.md>) · [overview ↑](<_index.md>) · section 6/6 of [Foundation model REST API reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - This article provides API reference details for Databricks Foundation Model APIs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/api-reference](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/api-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Text completion tasks are for generating responses to a single prompt. Unlike Chat, this task supports batched inputs: multiple independent prompts can be sent in one request. See [POST /serving-endpoints/{name}/invocations](https://docs.databricks.com/api/workspace/servingendpoints/query) for querying endpoint parameters.

### Completion request

| Field | Default | Type | Description |
| --- | --- | --- | --- |
| `prompt` |  | String or List[String] | **Required**. The prompts for the model. |
| `max_tokens` | `null` | `null`, which means no limit, or an integer greater than zero | The maximum number of tokens to generate. |
| `stream` | `true` | Boolean | Stream responses back to a client in order to allow partial results for requests. If this parameter is included in the request, responses are sent using the [Server-sent events](https://html.spec.whatwg.org/multipage/server-sent-events.html#server-sent-events) standard. |
| `temperature` | `1.0` | Float in [0,2] | The sampling temperature. 0 is deterministic and higher values introduce more randomness. |
| `top_p` | `1.0` | Float in (0,1] | The probability threshold used for nucleus sampling. |
| `top_k` | `null` | `null`, which means no limit, or an integer greater than zero | Defines the number of k most likely tokens to use for top-k-filtering. Set this value to 1 to make outputs deterministic. |
| `error_behavior` | `"error"` | `"truncate"` or `"error"` | For timeouts and context-length-exceeded errors. One of: `"truncate"` (return as many tokens as possible) and `"error"` (return an error). This parameter is only accepted by pay per token endpoints. |
| `n` | 1 | Integer greater than zero | The API returns `n` independent chat completions when `n` is specified. Recommended for workloads that generate multiple completions on the same input for additional inference efficiency and cost savings. Only available for provisioned throughput endpoints. |
| `stop` | [] | String or List[String] | Model stops generating further tokens when any one of the sequences in `stop` is encountered. |
| `suffix` | `""` | String | A string that is appended to the end of every completion. |
| `echo` | `false` | Boolean | Returns the prompt along with the completion. |
| `use_raw_prompt` | `true` for provisioned throughput, `false` for pay-per-token | Boolean | If `true`, pass the `prompt` directly into the model without any transformation. Defaults to `true` on provisioned throughput endpoints and `false` on pay-per-token endpoints. |

### Completion response

| Field | Type | Description |
| --- | --- | --- |
| `id` | String | Unique identifier for the text completion. |
| `choices` | [CompletionChoice](#chat-chunk) | A list of text completions. For every prompt passed in, `n` choices are generated if `n` is specified. Default `n` is 1. |
| `object` | String | The object type. Equal to `"text_completion"` |
| `created` | Integer | The time the completion was generated in seconds. |
| `usage` | [Usage](#usage) | Token usage metadata. |

#### `CompletionChoice`

| Field | Type | Description |
| --- | --- | --- |
| `index` | Integer | The index of the prompt in request. |
| `text` | String | The generated completion. |
| `finish_reason` | String | The reason the model stopped generating tokens. |

## Additional resources

- [Databricks Foundation Model APIs](<../foundation_model_apis.md>)
- [Use foundation models](<../score_foundation_models/_index.md>)

- [Detailed list of models supported by Databricks Foundation Model APIs](<../supported_models/_index.md>)
