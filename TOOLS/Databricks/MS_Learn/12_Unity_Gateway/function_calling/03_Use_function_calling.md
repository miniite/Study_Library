---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/function_calling/03_Use_function_calling"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/function-calling"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Function calling on Azure Databricks - Use function calling

[← Supported models](<02_Supported_models.md>) · [overview ↑](<_index.md>) · section 3/3 of [Function calling on Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn about function calling on Databricks, including what it is, when to use it and how to implement it with your AI applications.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/function-calling](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/function-calling); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To use function calling with your AI application, you must provide function `parameters` and a `description`.

The default behavior for `tool_choice` is `"auto"`. This lets the model decide which functions to call and whether to call them.

You can customize the default behavior depending on your use case. The following are your options:

- Set `tool_choice: "required"`. In this scenario, the model always calls one or more functions. The model selects which function or functions to call.
- Set `tool_choice: {"type": "function", "function": {"name": "my_function"}}`. In this scenario, the model calls only a specific function.
- Set `tool_choice: "none"` to disable function calling and have the model only generate a user-facing message.

The following is a single turn example using the OpenAI SDK and its `tools` parameter. See [Chat Completions API](<../api_reference/_index.md>) for additional syntax details.

Important

During Public Preview, function calling on Databricks is optimized for single turn function calling.

```python
import os
import json
from openai import OpenAI

DATABRICKS_TOKEN = os.environ.get('YOUR_DATABRICKS_TOKEN')
DATABRICKS_BASE_URL = os.environ.get('YOUR_DATABRICKS_BASE_URL')

client = OpenAI(
  api_key=DATABRICKS_TOKEN,
  base_url=DATABRICKS_BASE_URL
  )

tools = [
  {
    "type": "function",
    "function": {
      "name": "get_current_weather",
      "description": "Get the current weather in a given location",
      "parameters": {
        "type": "object",
        "properties": {
          "location": {
            "type": "string",
            "description": "The city and state, e.g. San Francisco, CA"
          },
          "unit": {
            "type": "string",
            "enum": [
              "celsius",
              "fahrenheit"
            ]
          }
        }
      }
    }
  }
]

messages = [{"role": "user", "content": "What is the current temperature of Chicago?"}]

response = client.chat.completions.create(
    model="databricks-meta-llama-3-3-70b-instruct",
    messages=messages,
    tools=tools,
    tool_choice="auto",
)

print(json.dumps(response.choices[0].message.model_dump()['tool_calls'], indent=2))
```

This parameter also supports [Computer Use (beta)](https://docs.anthropic.com/en/docs/build-with-claude/computer-use) for Claude models.

### JSON schema

Foundation Model APIs broadly support function definitions accepted by OpenAI. However, using a simpler JSON schema for function call definitions results in higher quality function call JSON generation. To promote higher quality generation, Foundation Model APIs only support a subset of [JSON schema specifications](https://json-schema.org/specification).

The following function call definition keys are not supported:

- Regular expressions using `pattern`.
- Complex nested or schema composition and validation using: `anyOf`, `oneOf`, `allOf`, `prefixItems`, or `$ref`.
- Lists of types except for the special case of `[type, “null”]` where one type in the list is a valid JSON type and the other is `"null"`

Additionally, the following limitations apply:

- The maximum number of keys specified in the JSON schema is `16`.
- Foundation Model APIs does not enforce length or size constraints for objects and arrays.
  - This includes keywords like `maxProperties`, `minProperties`, and `maxLength`.
- Heavily nested JSON schemas result in lower quality generation. If possible, try flattening the JSON schema for better results.

## Token usage

Prompt injection and other techniques are used to enhance the quality of tool calls. Doing so impacts the number of input and output tokens consumed by the model, which in turn results in billing implications. The more tools you use, the more your input tokens increase.

## Limitations

The following are limitations for function calling during Public Preview:

- For multi-turn function calling Databricks recommends the [supported Claude models](#function-calling-models).
- If using Llama 4 Maverick, the current function calling solution is optimized for single turn function calls. Multi-turn function calling is supported during the preview, but is under development.
- Parallel function calling is not supported.
- The maximum number of functions that can be defined in `tools` is 32 functions.
- For provisioned throughput support, function calling is only supported on new endpoints. You cannot add function calling to previously created endpoints.
- For Google Gemini endpoints, the `id` field on `function_call` and `function_response` is not supported.

## Notebook example

See the following notebook for detailed function calling examples

#### Function calling example notebook

[Get notebook](https://docs.databricks.com/notebooks/source/generative-ai/function-calling-examples.html)
