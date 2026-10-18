---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/api_reference/03_Tracing"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/api-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# MLflow API Reference - Tracing

[← Experiment management](<02_Experiment_management.md>) · [Evaluation and monitoring →](<04_Evaluation_and_monitoring.md>) · section 3/9 of [MLflow API Reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/9)** - Complete API reference for MLflow 3's GenAI capabilities with direct links to official documentation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/api-reference](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/api-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Instrument and capture execution traces from agents:

### SDK

- [`mlflow.delete_trace_tag()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.client.html#mlflow.client.MlflowClient.delete_trace_tag) - Remove a tag from a trace
- [`mlflow.get_current_active_span()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html#mlflow.get_current_active_span) - Get the currently active span
- [`mlflow.get_last_active_trace()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html) - Retrieve the most recently completed trace
- [`mlflow.get_last_active_trace_id()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html#mlflow.get_last_active_trace_id) - Get ID of the last active trace
- [`mlflow.get_trace()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.client.html#mlflow.client.MlflowClient.get_trace) - Retrieve a trace by ID
- [`mlflow.search_traces()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.client.html#mlflow.client.MlflowClient.search_traces) - Search and filter traces
- [`mlflow.set_trace_tag()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.client.html#mlflow.client.MlflowClient.set_trace_tag) - Add a tag to a trace
- [`mlflow.start_span()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.client.html#mlflow.client.MlflowClient.start_span) - Manually start a new span
- [`mlflow.trace`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html#mlflow.trace) - Decorator to automatically trace function execution
- [`mlflow.traceName`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html) - Context manager to set trace name
- [`mlflow.traceOutputs`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html) - Context manager to set trace outputs
- [`mlflow.tracing`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.tracing.html) - Tracing module with configuration functions
- [`mlflow.tracing.disable`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.tracing.html#mlflow.tracing.disable) - Disable tracing globally
- [`mlflow.tracing.disable_notebook_display()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.tracing.html#mlflow.tracing.disable_notebook_display) - Disable trace display in notebooks
- [`mlflow.tracing.enable`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.tracing.html#mlflow.tracing.enable) - Enable tracing globally
- [`mlflow.tracing.enable_notebook_display()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.tracing.html#mlflow.tracing.enable_notebook_display) - Enable trace display in notebooks
- [`mlflow.update_current_trace()`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.html#mlflow.update_current_trace) - Update metadata for the current trace

### Entities

- [`mlflow.entities.Trace`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.entities.html#mlflow.entities.Trace) - Complete trace with all spans and metadata
- [`mlflow.entities.TraceData`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.entities.html#mlflow.entities.TraceData) - Trace execution data
- [`mlflow.entities.TraceInfo`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.entities.html#mlflow.entities.TraceInfo) - Trace metadata and summary information
- [`mlflow.entities.Span`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.entities.html#mlflow.entities.Span) - Individual span within a trace
- [`mlflow.entities.SpanEvent`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.entities.html#mlflow.entities.SpanEvent) - Event occurring within a span
- [`mlflow.entities.SpanType`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.entities.html#mlflow.entities.SpanType) - Span type classification enum
- [`mlflow.entities.Document`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.entities.html#mlflow.entities.Document) - Document entity for RAG applications

### Tracing integrations

Auto-instrumentation for GenAI frameworks and libraries that provide a dedicated `autolog()` function. For the complete list of supported integrations — including those traced through an OpenAI-compatible client — see [MLflow Tracing Integrations](<../integrations/_index.md>).

- [`mlflow.ag2.autolog`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.ag2.html#mlflow.ag2.autolog) - AG2 integration
- [`mlflow.agno.autolog`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.agno.html#mlflow.agno.autolog) - Agno integration
- [`mlflow.anthropic.autolog`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.anthropic.html#mlflow.anthropic.autolog) - Anthropic Claude integration
- [`mlflow.autogen.autolog`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.autogen.html#mlflow.autogen.autolog) - Microsoft AutoGen integration
- [`mlflow.bedrock.autolog`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.bedrock.html#mlflow.bedrock.autolog) - AWS Bedrock integration
- [`mlflow.crewai.autolog`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.crewai.html#mlflow.crewai.autolog) - CrewAI integration
- [`mlflow.dspy.autolog`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.dspy.html#mlflow.dspy.autolog) - DSPy integration
- [`mlflow.gemini.autolog`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.gemini.html#mlflow.gemini.autolog) - Google Gemini integration
- [`mlflow.groq.autolog`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.groq.html#mlflow.groq.autolog) - Groq integration
- [`mlflow.haystack.autolog`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.haystack.html#mlflow.haystack.autolog) - Haystack integration
- [`mlflow.langchain.autolog`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.langchain.html#mlflow.langchain.autolog) - LangChain integration
- [`mlflow.litellm.autolog`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.litellm.html#mlflow.litellm.autolog) - LiteLLM integration
- [`mlflow.llama_index.autolog`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.llama_index.html#mlflow.llama_index.autolog) - LlamaIndex integration
- [`mlflow.mistral.autolog`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.mistral.html#mlflow.mistral.autolog) - Mistral AI integration
- [`mlflow.openai.autolog`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.openai.html#mlflow.openai.autolog) - OpenAI integration
- [`mlflow.pydantic_ai.autolog`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.pydantic_ai.html#mlflow.pydantic_ai.autolog) - PydanticAI integration
- [`mlflow.smolagents.autolog`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.smolagents.html#mlflow.smolagents.autolog) - Smolagents integration
- [`mlflow.strands.autolog`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.strands.html#mlflow.strands.autolog) - Strands Agents integration
