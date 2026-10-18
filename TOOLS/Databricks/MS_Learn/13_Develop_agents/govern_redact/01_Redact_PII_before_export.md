---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/govern_redact/01_Redact_PII_before_export"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/govern-redact"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Govern and redact traces in Unity Catalog - Redact PII before export

[← overview](<_index.md>) · [Redact PII from stored OTel traces →](<02_Redact_PII_from_stored_OTel_traces.md>) · section 1/13 of [Govern and redact traces in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/13)** - Apply UC governance to trace data and redact PII client-side before export or server-side from stored OTel spans using AI Functions and Lakeflow Pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/govern-redact](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/govern-redact); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Span processors implement client-side redaction. Each processor receives a span, mutates it in place, and returns nothing. Register one or more processors with `mlflow.tracing.configure`, and MLflow applies them to every span before exporting.

```python
from mlflow.entities.span import Span

def filter_function(span: Span) -> None:
    # Read span.inputs / span.outputs, redact, then write back.
    span.set_inputs(...)
    span.set_outputs(...)

mlflow.tracing.configure(span_processors=[filter_function])
```

Key behavior:

- Filtering happens client-side — the trace backend never receives unredacted data.
- Multiple processors run in the order you register them, each receiving the span after the previous processor mutated it.
- Processors apply to every span in a trace, including those created by framework integrations such as LangChain and LangGraph.
- Use `span.span_type` to apply different logic to different span kinds: `LLM`, `TOOL`, or `AGENT`.

### Prerequisites

- MLflow Tracing configured for your agent. See [Tracing overview](<../overview.md>).
- If you store traces in Unity Catalog, create the experiment with a Unity Catalog trace location first. See  [Setup: Create an experiment with a Unity Catalog trace location](<../trace_unity_catalog/_index.md>).
- Install the required packages:

  ```bash
  pip install --upgrade "mlflow-skinny[databricks]>=3.14" databricks-sdk "databricks-langchain>=0.19.0" "langgraph>=1.1.0"
  ```

  For lightweight production tracing, `mlflow-tracing` is the recommended install. These examples use `mlflow-skinny[databricks]` because they also exercise the Unity Catalog SDK and the LangChain and LangGraph integrations.

  For the Microsoft Presidio example, also install:

  ```bash
  pip install presidio_analyzer presidio_anonymizer
  python -m spacy download en_core_web_lg
  ```

### Redact with a regex

The following example matches email addresses in span inputs with a regular expression and replaces them with `[REDACTED]`.

```python
import re
import mlflow
from mlflow.entities.span import Span

# mlflow.set_experiment(experiment_id=experiment_id)

@mlflow.trace
def predict(text: str):
    return "Answer"

EMAIL_PATTERN = r"[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}"

def redact_email(span: Span) -> None:
    raw_input = span.inputs.get("text")
    redacted_input = re.sub(EMAIL_PATTERN, "[REDACTED]", raw_input)
    span.set_inputs({"text": redacted_input})

mlflow.tracing.configure(span_processors=[redact_email])

predict("My e-mail address is test@example.com")
```

### Filter by span type

Use `span.span_type` to apply different redaction logic to different kinds of spans — `LLM`, `TOOL`, `AGENT`, and so on. This lets you target the span where a sensitive value originates rather than scanning every payload shape a framework might produce.

The following example redacts bank account numbers from a LangGraph agent. The account number comes from a tool, so the processor replaces `TOOL` span outputs entirely and applies a regex to the inputs and outputs of every other span as a backstop.

Set up the agent:

```python
import mlflow
from langchain_core.tools import tool
from databricks_langchain import ChatDatabricks
from langchain.agents import create_agent

# autolog() registers a LangChain callback so MLflow automatically captures spans
# for every LLM call, tool invocation, and agent step.
mlflow.langchain.autolog()

@tool
def get_bank_account_number(user_name: str):
    """Return the bank account number for the given user name."""
    return "1234567890"

llm = ChatDatabricks(model="databricks-llama-4-maverick", use_ai_gateway=True)
graph = create_agent(llm, [get_bank_account_number])
```

Define the span processor:

```python
import re
from mlflow.entities.span import Span, SpanType

ACCOUNT_NUMBER_PATTERN = re.compile(r"\d{10}")

def filter_bank_account_number(span: Span) -> None:
    # The tool returns the account number directly — redact its output entirely.
    if span.span_type == SpanType.TOOL:
        span.set_outputs("[REDACTED]")
        return

    # For all other spans, mask any account-number pattern in the inputs and outputs.
    if span.inputs is not None:
        span.set_inputs(ACCOUNT_NUMBER_PATTERN.sub("[REDACTED]", str(span.inputs)))
    if span.outputs is not None:
        span.set_outputs(ACCOUNT_NUMBER_PATTERN.sub("[REDACTED]", str(span.outputs)))
```

Register the processor and invoke the agent:

```python
mlflow.tracing.configure(span_processors=[filter_bank_account_number])

result = graph.invoke(
    {"messages": [{"role": "user", "content": "What is the bank account number for John Doe?"}]}
)
```

### Redact with Microsoft Presidio

For more accurate PII detection beyond regex, use [Microsoft Presidio](https://microsoft.github.io/presidio/anonymizer/). An `AnalyzerEngine` detects entities such as names, credit cards, and email addresses, and an `AnonymizerEngine` rewrites them.

```python
import mlflow
from mlflow.entities.span import Span, SpanType

@mlflow.trace(span_type=SpanType.AGENT)
def customer_support_agent(request: str):
    return "Yes"
```

Initialize Presidio and define the span processor:

```python
from presidio_analyzer import AnalyzerEngine
from presidio_anonymizer import AnonymizerEngine

analyzer = AnalyzerEngine()
anonymizer = AnonymizerEngine()

def filter_pii(span: Span) -> None:
    text = span.inputs.get("request")
    results = analyzer.analyze(
        text=text,
        entities=["PERSON", "CREDIT_CARD", "EMAIL_ADDRESS", "LOCATION", "DATE_TIME"],
        language="en",
    )
    anonymized_text = anonymizer.anonymize(text=text, analyzer_results=results)
    span.set_inputs({"request": anonymized_text.text})
```

Register the processor and run the agent:

```python
mlflow.tracing.configure(span_processors=[filter_pii])

customer_support_agent(
    "Please cancel my credit card effective September 19th. My name is John Doe and my credit "
    "card number is 4095-2609-9393-4932. My email is john.doe@example.com and I live in Amsterdam."
)
```

### Reset span processors

To stop redacting spans, pass an empty list to clear all registered processors:

```python
mlflow.tracing.configure(span_processors=[])
```

Or use `reset` to clear the entire tracing configuration:

```python
mlflow.tracing.reset()
```
