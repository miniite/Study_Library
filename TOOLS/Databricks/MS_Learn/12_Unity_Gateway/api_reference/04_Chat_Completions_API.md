---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/api_reference/04_Chat_Completions_API"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/api-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Foundation model REST API reference - Chat Completions API

[← Responses API](<03_Responses_API.md>) · [Embeddings API →](<05_Embeddings_API.md>) · section 4/6 of [Foundation model REST API reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - This article provides API reference details for Databricks Foundation Model APIs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/api-reference](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/api-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Chat Completions API enables multi-turn conversations with a model. The model response provides the next `assistant` message in the conversation. See [POST /serving-endpoints/{name}/invocations](https://docs.databricks.com/api/workspace/servingendpoints/query) for querying endpoint parameters.

### Chat request

| Field | Default | Type | Description |
| --- | --- | --- | --- |
| `messages` |  | [ChatMessage](#chat-message) list | **Required**. A list of messages representing the current conversation. |
| `max_tokens` | `null` | `null`, which means no limit, or an integer greater than zero | The maximum number of tokens to generate. |
| `stream` | `true` | Boolean | Stream responses back to a client in order to allow partial results for requests. If this parameter is included in the request, responses are sent using the [Server-sent events](https://html.spec.whatwg.org/multipage/server-sent-events.html#server-sent-events) standard. |
| `temperature` | `1.0` | Float in [0,2] | The sampling temperature. 0 is deterministic and higher values introduce more randomness. |
| `top_p` | `1.0` | Float in (0,1] | The probability threshold used for nucleus sampling. |
| `top_k` | `null` | `null`, which means no limit, or an integer greater than zero | Defines the number of k most likely tokens to use for top-k-filtering. Set this value to 1 to make outputs deterministic. |
| `stop` | [] | String or List[String] | Model stops generating further tokens when any one of the sequences in `stop` is encountered. |
| `n` | 1 | Integer greater than zero | The API returns `n` independent chat completions when `n` is specified. Recommended for workloads that generate multiple completions on the same input for additional inference efficiency and cost savings. Only available for provisioned throughput endpoints. |
| `tool_choice` | `none` | String or [ToolChoiceObject](#tool-choice) | Used only in conjunction with the `tools` field. `tool_choice` supports a variety of keyword strings such as `auto`, `required`, and `none`. `auto` means that you are letting the model decide which (if any) tool is relevant to use. With `auto` if the model doesn't believe any of the tools in `tools` are relevant, the model generates a standard assistant message instead of a tool call. `required` means that the model picks the most relevant tool in `tools` and must generate a tool call. `none` means that the model does not generate any tool calls and instead must generate a standard assistant message. To force a tool call with a specific tool defined in `tools`, use a `ToolChoiceObject`. By default, if the `tools` field is populated `tool_choice = "auto"`. Else, the `tools` field defaults to `tool_choice = "none"` |
| `tools` | `null` | [ToolObject](#tool) | A list of `tools` that the model can call. Currently, `function` is the only supported `tool` type and a max of 32 functions are supported. |
| `response_format` | `null` | [ResponseFormatObject](#response-format) | An object specifying the format that the model must output. Accepted types are `text`, `json_schema` or `json_object` Setting to `{ "type": "json_schema", "json_schema": {...} }`  enables structured outputs which ensures the model follows your supplied JSON schema. Setting to `{ "type": "json_object" }` ensures the responses the model generates is valid JSON, but does not ensure that responses follow a specific schema. |
| `logprobs` | `false` | Boolean | This parameter indicates whether to provide the log probability of a token being sampled. |
| `top_logprobs` | `null` | Integer | This parameter controls the number of most likely token candidates to return log probabilities for at each sampling step. Can be 0-20. `logprobs` must be `true` if using this field. |
| `reasoning_effort` | Varies by model | String | Controls the level of reasoning effort the model should apply when generating responses. Accepted values are `"minimal"`, `"low"`, `"medium"`, `"high"`, `"xhigh"`, `"max"`, or `"none"`. Higher reasoning effort may result in more thoughtful and accurate responses but may increase latency and token usage. `"none"` disables reasoning on models that support disabling it. This parameter is only accepted by a limited set of models, and accepted values and defaults vary by model. See [Query reasoning models](<../query_reason_models/_index.md>) for per-model details. |
| `service_tier` | `null` | String | Set to `"priority"` to opt the request in to priority mode, which admits the request ahead of standard pay-per-token traffic for more consistent latency and availability. See [Priority pay-per-token for Foundation Model APIs](<../priority_mode.md>) for the supported models and regions. Set to `"default"` to explicitly use the default pay-per-token product. Omitting `service_tier` is equivalent to passing `"default"`. Any value other than `"default"` or `"priority"` returns an error. |

#### `ChatMessage`

| Field | Type | Description |
| --- | --- | --- |
| `role` | String | **Required**. The role of the author of the message. Can be `"system"`, `"user"`, `"assistant"` or `"tool"`. |
| `content` | String | The content of the message. **Required** for chat tasks that do not involve tool calls. |
| `tool_calls` | [ToolCall](#tool-call) list | The list of `tool_calls` that the model generated. Must have `role` as `"assistant"` and no specification for the `content` field. |
| `tool_call_id` | String | When `role` is `"tool"`, the ID associated with the `ToolCall` that the message is responding to. Must be empty for other `role` options. |

The `system` role can only be used once, as the first message in a conversation. It overrides the model's default system prompt.

#### `ToolCall`

A tool call action suggestion by the model. See [Function calling on Azure Databricks](<../function_calling/_index.md>).

| Field | Type | Description |
| --- | --- | --- |
| `id` | String | **Required**. A unique identifier for this tool call suggestion. |
| `type` | String | **Required**. Only `"function"` is supported. |
| `function` | [FunctionCallCompletion](#function-call-completion) | **Required**. A function call suggested by the model. |
| `cache_control` | String | Enables caching for your request. This parameter is only accepted by [Databricks-hosted Claude models](<../supported_models/_index.md>). See  [Prompt caching](<../score_foundation_models/_index.md>) for an example. |

#### `FunctionCallCompletion`

| Field | Type | Description |
| --- | --- | --- |
| `name` | String | **Required.** The name of the function the model recommended. |
| `arguments` | Object | **Required.** Arguments to the function as a serialized JSON dictionary. |

**Note**: `ToolChoiceObject`, `ToolObject`, and `FunctionObject` are defined in the [Responses API section](#tool-choice) and are shared between both APIs.

#### `ResponseFormatObject`

See [Structured outputs on Azure Databricks](<../structured_outputs.md>).

| Field | Type | Description |
| --- | --- | --- |
| `type` | String | **Required**. The type of response format being defined. Either `text` for unstructured text, `json_object` for unstructured JSON objects, or `json_schema` for JSON objects adhering to a specific schema. |
| `json_schema` | [JsonSchemaObject](#json-schema) | **Required**. The JSON schema to adhere to if `type` is set to `json_schema` |

#### `JsonSchemaObject`

See [Structured outputs on Azure Databricks](<../structured_outputs.md>).

| Field | Type | Description |
| --- | --- | --- |
| `name` | String | **Required**. The name of the response format. |
| `description` | String | A description of what the response format is for, used by the model to determine how to respond in the format. |
| `schema` | Object | **Required**. The schema for the response format, described as a JSON schema object. |
| `strict` | Boolean | Whether to enable strict schema adherence when generating the output. If set to `true`, the model follows the exact schema defined in the schema field. Only a subset of JSON schema is supported when strict is `true` |

### Chat response

For non-streaming requests, the response is a single chat completion object. For streaming requests, the response is a `text/event-stream` where each event is a completion chunk object. The top-level structure of completion and chunk objects is almost identical: only `choices` has a different type.

| Field | Type | Description |
| --- | --- | --- |
| `id` | String | Unique identifier for the chat completion. |
| `choices` | List[[ChatCompletionChoice](#chat-choice)] or List[[ChatCompletionChunk](#chat-chunk)] (streaming) | List of chat completion texts. `n` choices are returned if the `n` parameter is specified. |
| `object` | String | The object type. Equal to either `"chat.completions"` for non-streaming or `"chat.completion.chunk"` for streaming. |
| `created` | Integer | The time the chat completion was generated in seconds. |
| `model` | String | The model version used to generate the response. |
| `usage` | [Usage](#usage) | Token usage metadata. Might not be present on streaming responses. |
| `service_tier` | String | The service tier used for the request. Returns `"priority"` if priority mode was requested, otherwise `"default"`. |

#### `ChatCompletionChoice`

| Field | Type | Description |
| --- | --- | --- |
| `index` | Integer | The index of the choice in the list of generated choices. |
| `message` | [ChatMessage](#chat-message) | A chat completion message returned by the model. The role will be `assistant`. |
| `finish_reason` | String | The reason the model stopped generating tokens. |
| `extra_fields` | String | When using proprietary models from external model providers, the provider's APIs might include additional metadata in responses. Databricks filters these responses and returns only a subset of the provider's original fields. The `safetyRating` is the only extra field supported at this time, see the [Gemini documentation](https://ai.google.dev/api/generate-content#v1beta.SafetyRating) for more details. |

#### `ChatCompletionChunk`

| Field | Type | Description |
| --- | --- | --- |
| `index` | Integer | The index of the choice in the list of generated choices. |
| `delta` | [ChatMessage](#chat-message) | A chat completion message part of generated streamed responses from the model. Only the first chunk is guaranteed to have `role` populated. |
| `finish_reason` | String | The reason the model stopped generating tokens. Only the last chunk will have this populated. |
