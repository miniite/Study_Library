---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/api_reference/03_Responses_API"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/api-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Foundation model REST API reference - Responses API

[← Usage](<02_Usage.md>) · [Chat Completions API →](<04_Chat_Completions_API.md>) · section 3/6 of [Foundation model REST API reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - This article provides API reference details for Databricks Foundation Model APIs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/api-reference](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/api-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This Responses API reference applies to OpenAI models. To use the Responses request format with Anthropic Claude, Google Gemini, or Databricks-hosted open models, see [Query a model with the Open Responses API](<../query_open_responses_models.md>).

The Responses API enables multi-turn conversations with a model. Unlike Chat Completions, the Responses API uses `input` instead of `messages`.

### Responses API request

| Field | Default | Type | Description |
| --- | --- | --- | --- |
| `model` |  | String | **Required**. Model ID used to generate the response. |
| `input` |  | String or List[[ResponsesInput](#responses-input)] | **Required**. Text, image, or file inputs to the model, used to generate a response. Unlike `messages`, this field uses `input` to specify conversation content. |
| `instructions` | `null` | String | A system (or developer) message inserted into the model's context. |
| `max_output_tokens` | `null` | `null`, which means no limit, or an integer greater than zero | An upper bound for the number of tokens that can be generated for a response, including visible output tokens and reasoning tokens. |
| `temperature` | `1.0` | Float in [0,2] | The sampling temperature. 0 is deterministic and higher values introduce more randomness. |
| `top_p` | `1.0` | Float in (0,1] | The probability threshold used for nucleus sampling. |
| `stream` | `false` | Boolean | If set to true, the model response data will be streamed to the client as it is generated using server-sent events. |
| `stream_options` | `null` | [StreamOptions](#responses-stream-options) | Options for streaming responses. Only set this when you set `stream: true`. |
| `text` | `null` | [TextConfig](#responses-text-config) | Configuration options for a text response from the model. Can be plain text or structured JSON data. |
| `reasoning` | `null` | [ReasoningConfig](#responses-reasoning) | Reasoning configuration for gpt-5 and o-series models. |
| `tool_choice` | `"auto"` | String or [ToolChoiceObject](#tool-choice) | How the model should select which tool (or tools) to use when generating a response. See the `tools` parameter to see how to specify which tools the model can call. |
| `tools` | `null` | List[[ToolObject](#tool)] | An array of tools the model may call while generating a response. **Note**: Code interpreter and web search tools are not supported by Databricks. |
| `parallel_tool_calls` | `true` | Boolean | Whether to allow the model to run tool calls in parallel. |
| `max_tool_calls` | `null` | Integer greater than zero | The maximum number of total calls to built-in tools that can be processed in a response. |
| `metadata` | `null` | Object | Set of 16 key-value pairs that can be attached to an object. |
| `prompt_cache_key` | `null` | String | Used to cache responses for similar requests to optimize cache hit rates. Replaces the `user` field. |
| `prompt_cache_retention` | `null` | String | The retention policy for the prompt cache. Set to `"24h"` to enable extended prompt caching, which keeps cached prefixes active for longer, up to a maximum of 24 hours. |
| `service_tier` | `null` | String | `"priority"` to opt a request in to priority mode. See [Priority pay-per-token for Foundation Model APIs](<../priority_mode.md>) for the supported models and regions. Set to `"default"` to explicitly use the default pay-per-token product. Omitting `service_tier` is equivalent to passing `"default"`. Any value other than `"default"` or `"priority"` returns an error. |
| `safety_identifier` | `null` | String | A stable identifier used to help detect users of your application that may be violating usage policies. |
| `user` | `null` | String | **Deprecated**. Use `safety_identifier` and `prompt_cache_key` instead. |
| `truncation` | `null` | String | The truncation strategy to use for the model response. |
| `top_logprobs` | `null` | Integer | An integer between 0 and 20 specifying the number of most likely tokens to return at each token position, each with an associated log probability. |
| `include` | `null` | List[String] | Specify additional output data to include in the model response. |
| `prompt` | `null` | Object | Reference to a prompt template and its variables. |

**Unsupported parameters**: The following parameters are not supported by Databricks and will return a 400 error if specified:

- `background` - Background processing is not supported
- `store` - Stored responses is not supported
- `conversation` - Conversation API is not supported

#### `ResponsesInput`

The `input` field accepts either a string or a list of input message objects with role and content.

| Field | Type | Description |
| --- | --- | --- |
| `role` | String | **Required**. The role of the message author. Can be `"user"` or `"assistant"`. |
| `content` | String or List[[ResponsesContentBlock](#responses-content)] | **Required**. The content of the message, either as a string or array of content blocks. |

#### `ResponsesContentBlock`

Content blocks define the type of content in input and output messages. The content block type is determined by the `type` field.

##### `InputText`

| Field | Type | Description |
| --- | --- | --- |
| `type` | String | **Required**. Must be `"input_text"`. |
| `text` | String | **Required**. The text content. |

##### `OutputText`

| Field | Type | Description |
| --- | --- | --- |
| `type` | String | **Required**. Must be `"output_text"`. |
| `text` | String | **Required**. The text content. |
| `annotations` | List[Object] | Optional annotations for the text content. |

##### `InputImage`

| Field | Type | Description |
| --- | --- | --- |
| `type` | String | **Required**. Must be `"input_image"`. |
| `image_url` | String | **Required**. URL or base64-encoded data URI of the image. |

##### `InputFile`

| Field | Type | Description |
| --- | --- | --- |
| `type` | String | **Required**. Must be `"input_file"`. |
| `file_id` | String | File identifier if using uploaded files. |
| `filename` | String | The name of the file. |
| `file_data` | String | Base64-encoded data URI with format prefix. For example, PDF files use format `data:application/pdf;base64,<base64 data>`. |

##### `FunctionCall`

| Field | Type | Description |
| --- | --- | --- |
| `type` | String | **Required**. Must be `"function_call"`. |
| `id` | String | **Required**. Unique identifier for the function call. |
| `call_id` | String | **Required**. The call identifier. |
| `name` | String | **Required**. The name of the function being called. |
| `arguments` | Object/String | **Required**. The function arguments as JSON object or string. |

##### `FunctionCallOutput`

| Field | Type | Description |
| --- | --- | --- |
| `type` | String | **Required**. Must be `"function_call_output"`. |
| `call_id` | String | **Required**. The call identifier this output corresponds to. |
| `output` | String/Object | **Required**. The function output as string or JSON object. |

##### `CustomToolCall`

Returned in the response `output` array when a custom tool is called. Unlike function calls, custom tool calls return plain text `input` instead of JSON `arguments`.

| Field | Type | Description |
| --- | --- | --- |
| `type` | String | **Required**. Must be `"custom_tool_call"`. |
| `id` | String | **Required**. Unique identifier for this custom tool call. |
| `call_id` | String | **Required**. The call identifier. |
| `name` | String | **Required**. The name of the custom tool being called. |
| `input` | String | **Required**. The tool input as plain text (not JSON). |
| `status` | String | The status of the tool call. One of: `completed`, `in_progress`. |

##### `CustomToolCallOutput`

Use this input type to provide the result of a custom tool call back to the model in a multi-turn conversation.

| Field | Type | Description |
| --- | --- | --- |
| `type` | String | **Required**. Must be `"custom_tool_call_output"`. |
| `call_id` | String | **Required**. The call identifier this output corresponds to. |
| `output` | String | **Required**. The custom tool output as a string. |

#### `StreamOptions`

Configuration for streaming responses. Only used when `stream: true`.

| Field | Type | Description |
| --- | --- | --- |
| `include_usage` | Boolean | If true, include token usage information in the stream. Default is `false`. |

#### `TextConfig`

Configuration for text output, including structured outputs.

| Field | Type | Description |
| --- | --- | --- |
| `format` | [ResponsesFormatObject](#responses-format) | The format specification for the text output. |

#### `ResponsesFormatObject`

Specifies the output format for text responses.

| Field | Type | Description |
| --- | --- | --- |
| `type` | String | **Required**. The type of format: `"text"` for plain text, `"json_object"` for JSON, or `"json_schema"` for structured JSON. |
| `json_schema` | Object | **Required** when `type` is `"json_schema"`. The JSON schema object that defines the structure of the output. |

The `json_schema` object has the same structure as [JsonSchemaObject](#json-schema) documented in the Chat Completions API.

#### `ReasoningConfig`

Configuration for reasoning behavior in reasoning models (o-series and gpt-5 models).

| Field | Type | Description |
| --- | --- | --- |
| `effort` | String | The reasoning effort level: `"low"`, `"medium"`, or `"high"`. Default is `"medium"`. |
| `encrypted_content` | String | Encrypted reasoning content for stateless mode. Provided by the model in previous responses. |

#### `ToolObject`

See [Function calling on Azure Databricks](<../function_calling/_index.md>).

Note

The Responses API supports the following tool types: `function`, `custom`, `mcp`, `image_generation`, `shell`. Custom tools and grammar-based output formats are only available with GPT-5 series models (`gpt-5`, `gpt-5.1`, `gpt-5.2`).

| Field | Type | Description |
| --- | --- | --- |
| `type` | String | **Required**. The type of the tool. See note above for supported values. |
| `function` | [FunctionObject](#function) | Required when `type` is `function`. The function definition associated with the tool. |
| `name` | String | Required when `type` is `custom`. The name of the custom tool. |
| `description` | String | Required when `type` is `custom`. A description of what the custom tool does. |
| `format` | [CustomFormat](#custom-format) | Optional. When `type` is `custom`, specifies the output format. Defaults to `{"type": "text"}`. Can also use `{"type": "grammar", "definition": "<grammar>", "syntax": "lark"}` for structured output. Only supported with GPT-5 series models. |

#### `CustomToolObject`

Custom tools allow the model to return arbitrary string output instead of JSON-formatted function arguments. This is useful for code generation, applying patches, or other use cases where structured JSON is not required.

Note

Custom tools are only supported with GPT-5 series models (`gpt-5`, `gpt-5.1`, `gpt-5.2`) through the Responses API.

**Example custom tool:**

```json
{
  "type": "custom",
  "name": "code_exec",
  "description": "Executes arbitrary Python code. Return only valid Python code."
}
```

**Example custom tool with grammar:**

```json
{
  "type": "custom",
  "name": "apply_patch",
  "description": "Apply a patch to create or modify files.",
  "format": {
    "type": "grammar",
    "definition": "start: begin_patch hunk end_patch\nbegin_patch: \"*** Begin Patch\" LF\n...",
    "syntax": "lark"
  }
}
```

When a custom tool is called, the response contains a `custom_tool_call` output item with plain text `input` instead of JSON `arguments`.

#### `CustomFormat`

Grammar-based output formats are only supported with GPT-5 series models.

| Field | Type | Description |
| --- | --- | --- |
| `type` | String | **Required**. Either `"text"` for plain text output or `"grammar"` for grammar-constrained output. |
| `definition` | String | Required when `type` is `"grammar"`. The grammar definition string using Lark syntax. |
| `syntax` | String | Required when `type` is `"grammar"`. The grammar syntax. Currently only `"lark"` is supported. |

#### `FunctionObject`

| Field | Type | Description |
| --- | --- | --- |
| `name` | String | **Required**. The name of the function to be called. |
| `description` | Object | **Required**. The detailed description of the function. The model uses this description to understand the relevance of the function to the prompt and generate the tool calls with higher accuracy. |
| `parameters` | Object | The parameters the function accepts, described as a valid [JSON schema](https://json-schema.org/understanding-json-schema) object. If the tool is called, then the tool call is fit to the JSON schema provided. Omitting parameters defines a function without any parameters. The number of `properties` is limited to 15 keys. |
| `strict` | Boolean | Whether to enable strict schema adherence when generating the function call. If set to `true`, the model follows the exact schema defined in the schema field. Only a subset of JSON schema is supported when strict is `true` |

#### `ToolChoiceObject`

See [Function calling on Azure Databricks](<../function_calling/_index.md>).

| Field | Type | Description |
| --- | --- | --- |
| `type` | String | **Required**. The type of the tool to force. Supported values match the tool types in [ToolObject](#tool): `"function"`, `"custom"`, etc. |
| `function` | Object | Required when `type` is `"function"`. An object of the form `{"name": "my_function"}` where `"my_function"` is the name of a [FunctionObject](#function) in the `tools` field. |
| `name` | String | Required when `type` is `"custom"`. The name of the custom tool to force. Only supported with GPT-5 series models. |

### Responses API response

For non-streaming requests, the response is a single response object. For streaming requests, the response is a `text/event-stream` where each event is a response chunk.

| Field | Type | Description |
| --- | --- | --- |
| `id` | String | Unique identifier for the response. **Note**: Databricks encrypts this ID for security. |
| `object` | String | The object type. Equal to `"response"`. |
| `created_at` | Integer | The Unix timestamp (in seconds) when the response was created. |
| `status` | String | The status of the response. One of: `completed`, `failed`, `in_progress`, `cancelled`, `queued`, or `incomplete`. |
| `model` | String | The model version used to generate the response. |
| `output` | List[[ResponsesMessage](#responses-message)] | The output generated by the model, typically containing message objects. |
| `usage` | [Usage](#usage) | Token usage metadata. |
| `error` | [Error](#responses-error) | Error information if the response failed. |
| `incomplete_details` | [IncompleteDetails](#responses-incomplete-details) | Details about why the response is incomplete, if applicable. |
| `instructions` | String | The instructions provided in the request. |
| `max_output_tokens` | Integer | The maximum output tokens specified in the request. |
| `temperature` | Float | The temperature used for generation. |
| `top_p` | Float | The top\_p value used for generation. |
| `tools` | List[[ToolObject](#tool)] | The tools specified in the request. |
| `tool_choice` | String or [ToolChoiceObject](#tool-choice) | The tool\_choice setting from the request. |
| `parallel_tool_calls` | Boolean | Whether parallel tool calls were enabled. |
| `store` | Boolean | Whether the response was stored. |
| `metadata` | Object | The metadata attached to the response. |
| `service_tier` | String | The service tier used for the request. Returns `"priority"` if priority mode was requested, otherwise `"default"`. |

#### `ResponsesMessage`

Message objects in the `output` field containing the model's response content.

| Field | Type | Description |
| --- | --- | --- |
| `id` | String | **Required**. Unique identifier for the message. |
| `role` | String | **Required**. The role of the message. Either `"user"` or `"assistant"`. |
| `content` | List[[ResponsesContentBlock](#responses-content)] | **Required**. The content blocks in the message. |
| `status` | String | The status of the message processing. |
| `type` | String | **Required**. The object type. Equal to `"message"`. |

#### `Error`

Error information when a response fails.

| Field | Type | Description |
| --- | --- | --- |
| `code` | String | **Required**. The error code. |
| `message` | String | **Required**. A human-readable error message. |
| `param` | String | The parameter that caused the error, if applicable. |
| `type` | String | **Required**. The error type. |

#### `IncompleteDetails`

Details about why a response is incomplete.

| Field | Type | Description |
| --- | --- | --- |
| `reason` | String | **Required**. The reason the response is incomplete. |
