---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/structured_outputs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/structured-outputs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Structured outputs on Azure Databricks

**Learn page** · `feature-guide` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/structured-outputs)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about structured outputs on Databricks, including what it is, when to use it and how to implement it with your AI applications.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/structured-outputs](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/structured-outputs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Structured outputs on Azure Databricks let you generate responses in a defined JSON format as part of your AI application workflows. They work with any supported chat model through a `response_format` field. You use the same request format regardless of the underlying model provider. Azure Databricks handles any provider-specific translation for you, so you do not need to use a provider's native structured outputs format.

Tip

[Genie Code](<../11_Genie/genie_code.md>) can do this for you. Try this example prompt:

```
Query the databricks-gpt-oss-20b model with a JSON schema response format to extract title, authors, abstract, and keywords from a research paper description. Note: this model returns content as a list of blocks; extract the block with type "text" and parse it.
```

## What are structured outputs?

Structured outputs provide a way to generate structured data in the form of JSON objects from your input data. You can choose to generate text, unstructured JSON objects, and JSON objects that adhere to a specific JSON schema. Structured outputs are supported for chat models served using Foundation Model APIs pay-per-token and provisioned throughput endpoints.

Databricks recommends using structured outputs for the following scenarios:

- Extracting data from large amounts of documents. For example, identifying and classifying product review feedback as negative, positive or neutral.
- Batch inference tasks that require outputs to be in a specified format.
- Data processing, like turning unstructured data into structured data.

## Use structured outputs

Specify your structured outputs using `response_format` in your chat request. See [Foundation model REST API reference](<api_reference/_index.md>).

The following is an example of data extraction of research papers to a specific JSON schema.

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

response_format = {
      "type": "json_schema",
      "json_schema": {
        "name": "research_paper_extraction",
        "schema": {
          "type": "object",
          "properties": {
            "title": { "type": "string" },
            "authors": {
              "type": "array",
              "items": { "type": "string" }
            },
            "abstract": { "type": "string" },
            "keywords": {
              "type": "array",
              "items": { "type": "string" }
            }
          },
        },
        "strict": True
      }
    }

messages = [{
        "role": "system",
        "content": "You are an expert at structured data extraction. You will be given unstructured text from a research paper and should convert it into the given structure."
      },
      {
        "role": "user",
        "content": "..."
      }]

response = client.chat.completions.create(
    model="databricks-gpt-oss-20b",
    messages=messages,
    response_format=response_format
)

print(json.dumps(response.choices[0].message.model_dump()['content'], indent=2))
```

The following is an example of JSON extraction, but the JSON schema is not known before hand.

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

response_format = {
      "type": "json_object",
    }

messages = [
      {
        "role": "user",
        "content": "Extract the name, size, price, and color from this product description as a JSON object:\n<description>\nThe SmartHome Mini is a compact smart home assistant available in black or white for only $49.99. It's 5 inches wide.\n</description>"
      }]

response = client.chat.completions.create(
    model="databricks-gpt-oss-20b",
    messages=messages,
    response_format=response_format
)

print(json.dumps(response.choices[0].message.model_dump()['content'], indent=2))
```

### JSON schema

Foundation Model APIs broadly support structured outputs accepted by OpenAI. However, using a simpler JSON schema for JSON schema definitions results in higher quality JSON generation. To promote higher quality generation, Foundation Model APIs only support a subset of [JSON schema specifications](https://json-schema.org/specification).

The following function call definition keys are not supported:

- Regular expressions using `pattern`.
- Complex nested or schema composition and validation using: `anyOf`, `oneOf`, `allOf`, `prefixItems`, or `$ref`.
- Lists of types except for the special case of `[type, “null”]` where one type in the list is a valid JSON type and the other is `"null"`

## Structured outputs with Anthropic Claude models

The following example extracts data to a specific JSON schema using a Claude model. The only change from the previous examples is the `model` value.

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

response_format = {
      "type": "json_schema",
      "json_schema": {
        "name": "research_paper_extraction",
        "schema": {
          "type": "object",
          "properties": {
            "title": { "type": "string" },
            "authors": {
              "type": "array",
              "items": { "type": "string" }
            },
            "abstract": { "type": "string" },
            "keywords": {
              "type": "array",
              "items": { "type": "string" }
            }
          },
        },
        "strict": True
      }
    }

messages = [{
        "role": "system",
        "content": "You are an expert at structured data extraction. You will be given unstructured text from a research paper and should convert it into the given structure."
      },
      {
        "role": "user",
        "content": "..."
      }]

response = client.chat.completions.create(
    model="databricks-claude-sonnet-4-5",
    messages=messages,
    response_format=response_format
)

print(json.dumps(response.choices[0].message.model_dump()['content'], indent=2))
```

Claude models have additional constraints for structured outputs. See the Limitations section.

## Token usage

Prompt injection and other techniques are used to enhance the quality of structured outputs. Doing so impacts the number of input and output tokens consumed by the model, which in turn results in billing implications.

## Limitations

- The maximum number of keys specified in the JSON schema is `64`.
- Foundation Model APIs does not enforce length or size constraints for objects and arrays.
  - This includes keywords like `maxProperties`, `minProperties`, and `maxLength`.
- Heavily nested JSON schemas result in lower quality generation. If possible, try flattening the JSON schema for better results.

Anthropic Claude models have the following additional constraints for structured outputs:

- Only the `json_schema` structured output type is supported. `json_object` is not supported. For unconstrained output, omit `response_format`.
- Structured outputs are not supported with streaming. Set `stream` to `false` when you specify a `response_format`.
- The `response_format` parameter for Claude structured outputs cannot be combined with `tools` or `tool_choice`.
- `databricks-claude-opus-5-5`, `databricks-claude-sonnet-5-5`, `databricks-claude-haiku-5-5`, and `databricks-claude-fable-5-1` do not support `response_format` with the Chat Completions API. A request that specifies a `response_format` for these models returns an HTTP `400` error. For Opus 5.5, Sonnet 5.5, and Haiku 5.5, use the `format` field of `output_config` with the [Anthropic Messages API](<query_anthropic_messages.md>) instead.
- With `databricks-claude-opus-5`, a request can return a response with `finish_reason` set to `content_filter` if the model declines the structured output request. In that case, the output might not conform to the schema. Check `finish_reason` before you parse the output.
