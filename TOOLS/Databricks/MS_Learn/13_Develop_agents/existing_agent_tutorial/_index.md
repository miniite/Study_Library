---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/existing_agent_tutorial"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/existing-agent-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Add sessions and memory to an existing agent

**Learn page, split into 8 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/existing-agent-tutorial)

<!-- explainer:start -->
> **From Microsoft Learn** - Add Azure Databricks agent sessions, memory, and memory pipelines to an existing OpenAI Agents SDK, LangGraph, or custom Python agent with the AgentKit SDK.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/existing-agent-tutorial](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/existing-agent-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

If you already built an agent in Python, you can give it durable conversation history and long-term memory on Azure Databricks without rewriting it. In this tutorial, you connect the agent to a [session store](<../managed_sessions/_index.md>) that persists each conversation, a [memory store](<../managed_memory/_index.md>) that holds durable facts across conversations, and a [memory pipeline](<../memory_pipelines/_index.md>) that distills the stored conversations into memory. The steps cover agents built with the OpenAI Agents SDK, LangGraph, or any other Python framework, wherever the agent runs.

Tip

If you don't have an agent yet, start with the [Agent Bricks quickstart](<../quickstart.md>) instead. The Agent Bricks CLI scaffolds a new agent with sessions and memory already set up.

In this example, a support agent should resume a customer's conversation where it left off, and remember the customer's preferences in later, separate conversations.

For how sessions and memory relate, see [Agent memory and sessions](<../stateful_agents.md>).

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Step 2: Create a session store and a memory store](<02_Step_2_Create_a_session_store_and.md>)
3. [Step 3: Choose actor and session IDs](<03_Step_3_Choose_actor_and_session_ID.md>)
4. [Step 4: Persist conversations in the session store](<04_Step_4_Persist_conversations_in_th.md>)
5. [Step 5: Give the agent memory](<05_Step_5_Give_the_agent_memory.md>)
6. [Step 6: Create a memory pipeline](<06_Step_6_Create_a_memory_pipeline.md>)
7. [Step 7: Grant your deployed agent access](<07_Step_7_Grant_your_deployed_agent_a.md>)
8. [Step 8: Test the agent end to end](<08_Step_8_Test_the_agent_end_to_end.md>)
