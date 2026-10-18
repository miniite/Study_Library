---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/automatic_tracing/02_All_integrations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/automatic-tracing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automatic tracing and integrations - All integrations

[← Enable automatic tracing + Quickstart examples](<01_Enable_automatic_tracing_Quickstar.md>) · [overview ↑](<_index.md>) · section 2/2 of [Automatic tracing and integrations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - Add one line of code to automatically trace any of 30+ GenAI frameworks. Learn mlflow.\.autolog() and browse the full integration reference.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/automatic-tracing](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/automatic-tracing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Each page includes prerequisites, configuration options, and examples beyond the quickstart above.

### LLM providers

| Integration | Name |
| --- | --- |
| [Anthropic](<../anthropic.md>) | Anthropic |
| [AWS Bedrock](<../bedrock/_index.md>) | AWS Bedrock |
| [Databricks Foundation Model APIs](<../databricks_foundation_models.md>) | Databricks Foundation Model APIs |
| [DeepSeek](<../deepseek.md>) | DeepSeek |
| [Google Gemini](<../gemini.md>) | Google Gemini |
| [Groq](<../groq.md>) | Groq |
| [Mistral](<../mistral.md>) | Mistral |
| [Ollama](<../ollama.md>) | Ollama |
| [OpenAI](<../openai/_index.md>) | OpenAI |

### Agent frameworks and orchestrators

| Integration | Name |
| --- | --- |
| [AG2](<../ag2.md>) | AG2 |
| [Agno](<../agno.md>) | Agno |
| [AutoGen](<../autogen.md>) | AutoGen |
| [CrewAI](<../crewai.md>) | CrewAI |
| [DSPy](<../dspy.md>) | DSPy |
| [Haystack](<../haystack.md>) | Haystack |
| [LangChain](<../langchain.md>) | LangChain |
| [LangGraph](<../langgraph.md>) | LangGraph |
| [LlamaIndex](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/integrations/llama_) | LlamaIndex |
| [OpenAI Agents SDK](<../openai_agent.md>) | OpenAI Agents SDK |
| [PydanticAI](<../pydantic_ai.md>) | PydanticAI |
| [Semantic Kernel](<../semantic_kernel.md>) | Semantic Kernel |
| [Smolagents](<../smolagents.md>) | Smolagents |
| [Strands](<../strands.md>) | Strands |
| [Swarm](<../swarm.md>) | Swarm |
| [TxtAI](<../txtai.md>) | TxtAI |

### Utilities and other

| Integration | Name |
| --- | --- |
| [Claude Code](<../claude_code.md>) | Claude Code |
| [Instructor](<../instructor.md>) | Instructor |
| [LiteLLM](<../litellm.md>) | LiteLLM |
| [OpenTelemetry](<../open_telemetry.md>) | OpenTelemetry |

## Disable automatic tracing

```python
import mlflow

# Disable for a specific library
mlflow.openai.autolog(disable=True)

# Disable all autologging at once
mlflow.autolog(disable=True)
```

## Additional resources

- [Manual and custom tracing](<../manual_tracing/_index.md>) — add custom spans when autolog does not capture what you need
- [Store OpenTelemetry traces in Unity Catalog](<../trace_unity_catalog/_index.md>) — governed, SQL-queryable trace storage for production
- [View traces in the Databricks MLflow UI](<../ui_traces/_index.md>) — explore traces in the MLflow UI
- [Production monitoring](<../production_monitoring/_index.md>) — run scorers on production traces to monitor agent quality

**Next step:** [Manual and custom tracing](<../manual_tracing/_index.md>)
