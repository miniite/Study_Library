---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/guidelines/03_Guidelines_judge_global_guidelines"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/judges/guidelines"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a guidelines LLM judge - `Guidelines()` judge: global guidelines

[← How guidelines work](<02_How_guidelines_work.md>) · [`ExpectationsGuidelines()` judge: per-row guidelines →](<04_ExpectationsGuidelines_judge_per_r.md>) · section 3/7 of [Create a guidelines LLM judge](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Guidelines judges in MLflow evaluate GenAI outputs against pass/fail natural-language criteria for compliance, tone, and accuracy, with no evaluation code required.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/judges/guidelines](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/eval-monitor/concepts/judges/guidelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `Guidelines` judge applies uniform guidelines across all rows in your evaluation or traces in production monitoring. It automatically extracts request and response data from your trace and evaluates it against your guidelines.

In your guideline, refer to the app's inputs as the `request` and the app's outputs as the `response`. The following code creates some simple guidelines.

```python
from mlflow.genai.scorers import Guidelines
import mlflow

# Example data
data = [
    {
        "inputs": {"question": "What is the capital of France?"},
        "outputs": {"response": "The capital of France is Paris."}
    },
    {
        "inputs": {"question": "What is the capital of Germany?"},
        "outputs": {"response": "The capital of Germany is Berlin."}
    }
]

# Create scorers with global guidelines
english = Guidelines(
    name="english",
    guidelines=["The response must be in English"]
)

clarity = Guidelines(
    name="clarity",
    guidelines=["The response must be clear, coherent, and concise"],
    model="databricks:/databricks-gpt-oss-120b",  # Optional custom judge model
)

# Evaluate with global guidelines
results = mlflow.genai.evaluate(
    data=data,
    scorers=[english, clarity]
)
```

The following example creates an evaluation dataset containing sample inputs and outputs. It then defines and executes a guideline that judges the tone of the response.

```python
from mlflow.genai.scorers import Guidelines
import mlflow

# Create evaluation dataset with pre-computed outputs
eval_dataset = [
    {
        "inputs": {
            "messages": [{"role": "user", "content": "My order hasn't arrived yet"}]
        },
        "outputs": {
            "choices": [{
                "message": {
                    "content": "I understand your concern about the delayed order. Let me help you track it right away."
                }
            }]
        },
    },
    {
        "inputs": {
            "messages": [{"role": "user", "content": "How do I reset my password?"}]
        },
        "outputs": {
            "choices": [{
                "message": {
                    "content": "To reset your password, click 'Forgot Password' on the login page. You'll receive an email within 5 minutes."
                }
            }]
        },
    }
]

# Run evaluation on existing outputs
results = mlflow.genai.evaluate(
    data=eval_dataset,
    scorers=[Guidelines(name="tone", guidelines="The response must maintain a courteous, respectful tone throughout. It must show empathy for customer concerns in the request"),]
)
```

### Parameters

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | `str` | Yes | Name for the judge, displayed in evaluation results |
| `guidelines` | `str \| list[str]` | Yes | Guidelines to apply uniformly to all rows |
| `model` | `str` | No | Custom judge model |

### How the Guidelines judge parses your app's inputs and outputs

The Guidelines judge automatically extracts data from your trace to create the guideline's context with the keys `request` and `response`.

### Request

The `request` field is extracted from the provided `inputs`.

- If `inputs` contains a `messages` key with an [array of OpenAI format chat messages](https://platform.openai.com/docs/api-reference/chat/create#chat-create-messages) then:
  - If there is a single message, `request` is that message's `content`.
  - If there is more than one message, `request` is the entire messages array serialized to a JSON string.
- Otherwise, `request` is the entire `inputs` dict serialized to a JSON string.

### Request examples

**Single message input**:

```python
# Input
inputs = {
    "messages": [
        {"role": "user", "content": "How can I reset my password?"}
    ]
}

# Parsed request
"How can I reset my password?"
```

**Multi-turn conversation**:

```python
# Input
inputs = {
    "messages": [
        {"role": "user", "content": "What is MLflow?"},
        {"role": "assistant", "content": "MLflow is an open source AI engineering platform..."},
        {"role": "user", "content": "Tell me more about tracing"}
    ]
}

# Parsed request (JSON string)
'[{"role": "user", "content": "What is MLflow?"}, {"role": "assistant", "content": "MLflow is an open source AI engineering platform..."}, {"role": "user", "content": "Tell me more about tracing"}]'
```

**Arbitrary dict**:

```python
# Input
inputs = {"key1": "Explain MLflow evaluation", "key2": "something else"}

# Parsed request
'{"key1": "Explain MLflow evaluation", "key2": "something else"}'
```

### Response

The `response` field is extracted from the provided `outputs`:

- If `outputs` contains an OpenAI format [ChatCompletions](https://platform.openai.com/docs/api-reference/chat/object) object:
  - `response` is the first choice's `content`
- If `outputs` contains a `messages` key with an [array of OpenAI format chat messages](https://platform.openai.com/docs/api-reference/chat/create#chat-create-messages)
  - `response` is the last message's `content`
- Otherwise, `response` is the `outputs` serialized to a JSON string.

### Response examples

**ChatCompletion output**:

```python
# Output (simplified)
outputs = {
    "choices": [{
        "message": {
            "content": "MLflow evaluation helps measure GenAI quality..."
        }
    }]
}

# Parsed response
"MLflow evaluation helps measure GenAI quality..."
```

**Messages format output**:

```python
# Output
outputs = {
    "messages": [
        {"role": "user", "content": "What are the ..."},
        {"role": "assistant", "content": "Here are the key features..."}
    ]
}

# Parsed response
"Here are the key features..."
```

**Arbitrary dict**:

```python
# Input
inputs = {"key1": "Explain MLflow evaluation", "key2": "something else"}

# Parsed request
'{"key1": "Explain MLflow evaluation", "key2": "something else"}'
```
