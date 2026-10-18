---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/query_reason_models/03_Manage_reasoning_across_multiple_t"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-reason-models"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query reasoning models - Manage reasoning across multiple turns

[← Query examples](<02_Query_examples.md>) · [overview ↑](<_index.md>) · section 3/3 of [Query reasoning models](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to write query requests for foundation models optimized for reasoning tasks served by Unity Gateway.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-reason-models](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-reason-models); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section is specific to the `databricks-claude-sonnet-4-5` model.

In multi-turn conversations, only the reasoning blocks associated with the last assistant turn or tool-use session are visible to the model and counted as input tokens.

If you don't want to pass reasoning tokens back to the model (for example, you don't need it to reason over its prior steps), you can omit the reasoning block entirely. For example:

```python
response = client.chat.completions.create(
    model="system.ai.claude-sonnet-4-5",
    messages=[
        {"role": "user", "content": "Why is the sky blue?"},
        {"role": "assistant", "content": text_content},
        {"role": "user", "content": "Can you explain in a way that a 5-year-old child can understand?"}
    ],
    max_tokens=20480,
    extra_body={
        "thinking": {
            "type": "enabled",
            "budget_tokens": 10240
        }
    }
)

answer = response.choices[0].message.content[1]["text"]
print("Answer:", answer)
```

However, if you do need the model to reason over its previous reasoning process - for instance, if you're building experiences that surface its intermediate reasoning - you must include the full, unmodified assistant message, including the reasoning block from the previous turn. Here's how to continue a thread with the full assistant message:

```python
assistant_message = response.choices[0].message

response = client.chat.completions.create(
    model="system.ai.claude-sonnet-4-5",
    messages=[
        {"role": "user", "content": "Why is the sky blue?"},
        {"role": "assistant", "content": text_content},
        {"role": "user", "content": "Can you explain in a way that a 5-year-old child can understand?"},
        assistant_message,
        {"role": "user", "content": "Can you simplify the previous answer?"}
    ],
    max_tokens=20480,
    extra_body={
        "thinking": {
            "type": "enabled",
            "budget_tokens": 10240
        }
    }
)

answer = response.choices[0].message.content[1]["text"]
print("Answer:", answer)
```

### Open Responses API

When you use the [Open Responses API](<../query_open_responses_models.md>), reasoning is returned as `reasoning` items in the response `output`. To let the model reason over its previous thinking in a later turn, include those `reasoning` items—with their `encrypted_content` field unchanged—in the next request's `input`.

A `reasoning` item returned in the response output has the following shape:

```json
{
  "type": "reasoning",
  "id": "rs_abc123",
  "content": [{ "type": "reasoning_text", "text": "Let me work through the question..." }],
  "encrypted_content": "<opaque-provider-signature>"
}
```

To continue the conversation, send the previous turn's output back in `input`, with the `reasoning` item preserved verbatim:

```json
{
  "model": "databricks-claude-sonnet-4-5",
  "input": [
    { "role": "user", "content": "Why is the sky blue?" },
    {
      "type": "reasoning",
      "id": "rs_abc123",
      "content": [{ "type": "reasoning_text", "text": "Let me work through the question..." }],
      "encrypted_content": "<opaque-provider-signature>"
    },
    { "role": "assistant", "content": "The sky is blue because of Rayleigh scattering..." },
    { "role": "user", "content": "Can you explain it for a five-year-old?" }
  ]
}
```

The `encrypted_content` value carries provider-specific reasoning state. If it's dropped or modified, the model can't reason over its earlier thinking. This applies to Anthropic Claude and Google Gemini models.

## How does a reasoning model work?

Reasoning models introduce special reasoning tokens in addition to the standard input and output tokens. These tokens let the model "think" through the prompt, breaking it down and considering different ways to respond. After this internal reasoning process, the model generates its final answer as visible output tokens. Some models, like `databricks-claude-sonnet-4-5`, display these reasoning tokens to users, while others, such as the OpenAI o series, discard them and do not expose them in the final output.

## Additional resources

- [Query an embedding model](<../query_embedding_models.md>).
- [Query a chat model](<../query_chat_models/_index.md>).
- [Query vision models](<../query_vision_models/_index.md>).
