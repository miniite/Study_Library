---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/non_conversational_agents/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/non-conversational-agents"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Non-conversational AI agents using MLflow - Requirements

[← overview](<_index.md>) · [Set up the service principal →](<02_Set_up_the_service_principal.md>) · section 1/10 of [Non-conversational AI agents using MLflow](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/10)** - Build non-conversational agents that process structured inputs and provide specific outputs without maintaining conversation state using Custom Agents.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/non-conversational-agents](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/non-conversational-agents); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Dependencies:

- MLflow 3.2.0 or above
- databricks-agents 1.2.0 or above
- databricks-sdk[openai] for LLM integration
- Python 3.10 or above

Workspace access:

- Access to Foundation Model APIs (default: Claude 4.5 Sonnet, configurable)
- Access to a catalog and schema for registration of the AI model

```python
%pip install --upgrade mlflow[databricks]==3.6.0 pydantic databricks-sdk[openai] databricks-agents databricks-sdk
%restart_python
```

## Example scenario

The agent in this example processes structured questions about financial document content and provides yes/no answers with reasoning. Users provide both the document text and questions directly in the input, eliminating the need for vector search infrastructure in this simplified example. This demonstrates how non-conversational agents can handle well-defined tasks without conversation context.

You can extend this example for production use cases by integrating additional tools and capabilities. Examples include vector search for document retrieval, MCP (Model Context Protocol) tools for external integrations, or other Databricks agents like Genie for structured data access.
