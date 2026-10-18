---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/author_agent/05_Step_4_Govern_LLM_usage_from_your"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/author-agent"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run agents on Databricks Apps using the legacy agent server - Step 4. Govern LLM usage from your agents on Databricks Apps with Unity Gateway

[← Step 3. Add tools to your agent](<04_Step_3_Add_tools_to_your_agent.md>) · [Advanced authoring topics →](<06_Advanced_authoring_topics.md>) · section 5/9 of [Run agents on Databricks Apps using the legacy agent server](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/9)** - Deploy an agent to Databricks Apps with the legacy MLflow AgentServer, and see how it compares to the Agent Bricks CLI, DurableAgentServer, and Agent Runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/author-agent](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/author-agent); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Route your agent's LLM calls through [Unity Gateway](<../../28_AI_governance/ai_gateway.md>) so every request is governed by the same controls regardless of which provider answers it. With the gateway in the request path, you can centralize permissions, attribute cost per app, swap models, and inspect or replay traffic without modifying agent code or rotating provider credentials.

1. Point your agent at a Unity Gateway endpoint. In your agent code, pass the Unity Gateway endpoint name as the `model` argument and set `use_ai_gateway=True` on the Azure Databricks LLM client. The client routes traffic through the gateway and handles authentication automatically.

   ### OpenAI

   ```python
   from agents import Agent, set_default_openai_api, set_default_openai_client
   from databricks_openai import AsyncDatabricksOpenAI

   set_default_openai_client(AsyncDatabricksOpenAI(use_ai_gateway=True))
   set_default_openai_api("chat_completions")

   agent = Agent(
       name="Agent",
       instructions="You are a helpful assistant.",
       model="<ai-gateway-endpoint>",
   )
   ```

   ### LangGraph

   ```python
   from databricks_langchain import ChatDatabricks

   llm = ChatDatabricks(
       model="<ai-gateway-endpoint>",
       use_ai_gateway=True,
   )
   ```

   For additional API surfaces (OpenAI Responses API, Anthropic Messages API, Google Gemini) and REST examples, see [Query foundation and embedding models](<../../12_Unity_Gateway/query_model_services.md>).
