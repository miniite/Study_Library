---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/score_foundation_models/06_Prompt_caching"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/score-foundation-models"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use foundation models - Prompt caching

[← Function calling](<05_Function_calling.md>) · [overview ↑](<_index.md>) · section 6/6 of [Use foundation models](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn which options are available to write query requests for supported foundation model types and how to send those requests to a model serving endpoint.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/score-foundation-models](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/score-foundation-models); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Prompt caching is supported for Databricks-hosted Claude models as part of [Foundation Model APIs](<../foundation_model_apis.md>).

You can specify the `cache_control` parameter in your query requests to cache the following:

- Text content messages in the `messages.content` array.
- Thinking messages content in the `messages.content` array.
- Images content blocks in the `messages.content` array.
- Tool use, results and definitions in the `tools` array.

See [Foundation model REST API reference](<../api_reference/_index.md>).

### TextContent

```json
{
  "messages": [
    {
      "role": "user",
      "content": [
        {
          "type": "text",
          "text": "What's the date today?",
          "cache_control": { "type": "ephemeral" }
        }
      ]
    }
  ]
}
```

### ReasonContent

```json
{
  "messages": [
    {
      "role": "assistant",
      "content": [
        {
          "type": "reasoning",
          "summary": [
            {
              "type": "summary_text",
              "text": "Thinking...",
              "signature": "[optional]"
            },
            {
              "type": "summary_encrypted_text",
              "data": "[encrypted text]"
            }
          ]
        }
      ]
    }
  ]
}
```

### ImageContent

Image message content must use the encoded data as its source. URLs are not supported.

```json
{
  "messages": [
    {
      "role": "user",
      "content": [
        {
          "type": "text",
          "text": "What’s in this image?"
        },
        {
          "type": "image_url",
          "image_url": {
            "url": "data:image/jpeg;base64,[content]"
          },
          "cache_control": { "type": "ephemeral" }
        }
      ]
    }
  ]
}
```

### ToolCallContent

```json
{
  "messages": [
    {
      "role": "assistant",
      "content": "Ok, let’s get the weather in New York.",
      "tool_calls": [
        {
          "type": "function",
          "id": "123",
          "function": {
            "name": "get_weather",
            "arguments": "{\"location\":\"New York, NY\"}"
          },
          "cache_control": { "type": "ephemeral" }
        }
      ]
    }
  ]
}
```

Note

The Databricks REST API is OpenAI-compatible and differs from the Anthropic API. These differences also impact response objects like the following:

- Output is returned in the `choices` field.
- Streaming chunk format. All chunks adhere to the same format where `choices` contains the response `delta` and usage is returned in every chunk.
- Stop reason is returned in the `finish_reason` field.
  - Anthropic uses: `end_turn`, `stop_sequence`, `max_tokens`, and `tool_use`
  - Respectively, Databricks uses: `stop`, `stop`, `length`, and `tool_calls`

## Chat with supported LLMs using AI Playground

You can interact with supported large language models using the [AI Playground](<../../13_Develop_agents/ai_playground.md>). The AI Playground is a chat-like environment where you can test, prompt, and compare LLMs from your Azure Databricks workspace.

![AI playground](<../../_media/ai_playground_e92a2c_91835d.png>)

## Additional resources

- [Log requests and responses for serving endpoints (legacy)](<../inference_tables_serving_endpoints/_index.md>)
- [Deploy batch inference pipelines](<../../15_Machine_learning/batch_inference_pipelines/_index.md>)
- [Databricks Foundation Model APIs](<../foundation_model_apis.md>)
- [External models](<../external_models/_index.md>)
- [Tutorial: Create external model endpoints to query OpenAI models](<../../15_Machine_learning/external_models_tutorial/_index.md>)
- [Detailed list of models supported by Databricks Foundation Model APIs](<../supported_models/_index.md>)
- [Foundation model REST API reference](<../api_reference/_index.md>)
