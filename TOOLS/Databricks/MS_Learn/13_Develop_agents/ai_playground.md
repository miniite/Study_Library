---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/ai_playground"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/large-language-models/ai-playground"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Chat with LLMs and prototype AI apps using AI Playground

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/large-language-models/ai-playground)

<!-- explainer:start -->
> **From Microsoft Learn** - Chat with supported large language models using Databricks AI Playground available in your Databricks workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/large-language-models/ai-playground](https://learn.microsoft.com/en-us/azure/databricks/large-language-models/ai-playground); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Warning

Building agents in AI Playground is a [legacy](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/databricks-runtime-ver) approach. To build and test agents, use the [Agent Bricks CLI](<agent_bricks_cli/_index.md>) and run your agent locally with `agentbricks dev`. To query models from code, see [Query foundation and embedding models](<../12_Unity_Gateway/query_model_services.md>).

The AI Playground is a chat environment for Large Language Models (LLMs).
In the playground, you can interactively test, prompt, and compare LLMs, as well as prototype tool-calling agents and question-answering bots.

## Requirements

- Your Databricks workspace must be in a region that supports [Foundation Models](<../12_Unity_Gateway/foundation_model_overview/_index.md>). See [Model serving features availability](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#azure-model-serving).
- Models called in AI Playground may be subject to license requirements and use policies. See [Applicable model terms](<../12_Unity_Gateway/acceptable_use_models.md>).

Note

If Playground is not available in your workspace, reach out to your Databricks account team for more information.

## Use AI Playground

To use the AI Playground:

1. Select **Playground** from the left navigation pane under **AI/ML**.
2. Select the model you want to interact with using the dropdown list on top.
3. You can do either of the following:
   1. Type in your question or prompt.
   2. Select a sample AI instruction from those listed in the window.
4. You can select the **+** to add an endpoint. Doing so allows you to compare multiple model responses side-by-side.



## Prototype AI agents in AI Playground

You can also get started building AI agents in AI Playground. For more information, see [Get started: Query LLMs and prototype agents with no code](<../04_Get_started_tutorials/gen_ai_llm_agent.md>).
