---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/manual_tracing/02_The_mlflow_trace_decorator"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/manual-tracing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manual and custom tracing - The `@mlflow.trace` decorator

[← Which method?](<01_Which_method.md>) · [The `mlflow.start_span()` context manager →](<03_The_mlflow_start_span_context_mana.md>) · section 2/9 of [Manual and custom tracing](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/9)** - Instrument agents manually with @mlflow\.trace, mlflow\.start\_span, or the TypeScript SDK for precise control when automatic tracing needs supplementing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/manual-tracing](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/manual-tracing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The [`@mlflow.trace`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html#mlflow.trace) decorator creates a span for any Python function. It automatically captures the function name, inputs, outputs, and execution time, and manages parent-child relationships and exception recording with no extra code.

```python
import mlflow

@mlflow.trace(span_type="func", attributes={"key": "value"})
def add_1(x):
    return x + 1

@mlflow.trace(span_type="func", attributes={"key1": "value1"})
def minus_1(x):
    return x - 1

@mlflow.trace(name="Trace Test")
def trace_test(x):
    step1 = add_1(x)
    return minus_1(step1)

trace_test(4)
```

![Tracing decorator](<../../_media/trace_decorator_bb8586_e79efe.png>)

Note

When a trace contains multiple spans with the same name, MLflow appends an auto-incrementing suffix — `_1`, `_2`, and so on.

### Customize spans

The decorator accepts three optional arguments:

- `name` — overrides the default span name (the function name)
- `span_type` — sets the span type; use a built-in [Span Type](#span-types) or a custom string
- `attributes` — adds key-value metadata to the span

To update attributes dynamically from inside the function, call [`mlflow.get_current_active_span()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html#mlflow.get_current_active_span):

```python
from mlflow.entities import SpanType

@mlflow.trace(span_type=SpanType.LLM)
def invoke(prompt: str):
    model_id = "gpt-4o-mini"
    span = mlflow.get_current_active_span()
    span.set_attributes({"model": model_id})
    return client.invoke(messages=[{"role": "user", "content": prompt}], model=model_id)
```

### Use with other decorators

Place `@mlflow.trace` as the **outermost** decorator. If it isn't first, it may miss modifications made by inner decorators and produce incomplete traces.

```python
# Correct: @mlflow.trace is outermost
@mlflow.trace(name="my_function")
@other_decorator
def my_function(x, y):
    return x + y
```

### Add trace tags and UI previews

Use [`mlflow.update_current_trace()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html#mlflow.update_current_trace) inside a traced function to customize the `Request` / `Response` preview columns in the Traces UI. The same call can attach tags; for the full tags-and-metadata workflow, see [Enrich traces: tags, context, and feedback](<../enrich_traces/_index.md>).

```python
@mlflow.trace(name="Summarization Pipeline")
def summarize_document(document_content: str, user_instructions: str):
    mlflow.update_current_trace(tags={"environment": "production"})

    request_p = f"Doc: {document_content[:30]}... Instr: {user_instructions[:30]}..."
    mlflow.update_current_trace(request_preview=request_p)

    summary = generate_summary(document_content, user_instructions)

    mlflow.update_current_trace(response_preview=f"Summary: {summary[:50]}...")
    return summary
```

### Exception handling

When an exception is raised inside a traced function, the span is automatically marked as failed and the exception details are recorded in the span's `Events` tab.

### Multi-threading

MLflow tracing is thread-safe and isolates traces per thread by default. To create one trace that spans multiple threads, copy the execution context from the main thread into each worker:

```python
import contextvars
from concurrent.futures import ThreadPoolExecutor, as_completed
import mlflow
import openai

client = openai.OpenAI()
mlflow.openai.autolog()

@mlflow.trace
def worker(question: str) -> str:
    messages = [
        {"role": "system", "content": "You are a helpful assistant."},
        {"role": "user", "content": question},
    ]
    response = client.chat.completions.create(
        model="gpt-4o-mini", messages=messages, temperature=0.1, max_tokens=100
    )
    return response.choices[0].message.content

@mlflow.trace
def main(questions: list[str]) -> list[str]:
    results = []
    with ThreadPoolExecutor(max_workers=2) as executor:
        futures = []
        for question in questions:
            ctx = contextvars.copy_context()               # copy context in main thread
            futures.append(executor.submit(ctx.run, worker, question))  # run in copy
        for future in as_completed(futures):
            results.append(future.result())
    return results

main(["What is the capital of France?", "What is the capital of Germany?"])
```

![Multi-threaded tracing](<../../_media/tracing_multi_thread_47f099_067d8f.png>)

Tip

`asyncio` tasks inherit the context automatically — no manual copy needed for `async`/`await` code.

### Streaming outputs

The decorator supports generator and async generator functions (MLflow 2.20.2+). By default, MLflow collects all yielded values as a list in the span output. Pass an `output_reducer` to aggregate stream chunks into a single value — the reducer receives the full list once iteration is complete:

```python
@mlflow.trace(output_reducer=lambda chunks: "".join(chunks))
def stream_text():
    for word in ["Hello", " ", "World", "!"]:
        yield word
# Span output: "Hello World!"
```

Raw chunks remain visible in the span's `Events` tab for debugging, regardless of whether you use a reducer. For provider SDK streams whose chunks aren't plain strings — such as OpenAI's `ChatCompletionChunk` objects — write a reducer that accumulates the deltas into a single response object.

Tip

For OpenAI in production, prefer [automatic tracing for OpenAI](<../openai/_index.md>), which handles streaming automatically.

Supported function types:

| Function type | Supported |
| --- | --- |
| Sync | All versions |
| Async | MLflow 2.16.0+ |
| Generator (sync or async) | MLflow 2.20.2+ |
