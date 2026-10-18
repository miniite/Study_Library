---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/existing_agent_tutorial/05_Step_5_Give_the_agent_memory"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/existing-agent-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Add sessions and memory to an existing agent - Step 5: Give the agent memory

[← Step 4: Persist conversations in the session store](<04_Step_4_Persist_conversations_in_th.md>) · [Step 6: Create a memory pipeline →](<06_Step_6_Create_a_memory_pipeline.md>) · section 5/8 of [Tutorial: Add sessions and memory to an existing agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Add Azure Databricks agent sessions, memory, and memory pipelines to an existing OpenAI Agents SDK, LangGraph, or custom Python agent with the AgentKit SDK.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/existing-agent-tutorial](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/existing-agent-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Session history covers one conversation. To use what the agent learned in earlier conversations, connect the agent to the memory store. There are two patterns, and you can combine them:

- **Memory tools:** The model decides when to recall memory and when to save a new fact.
- **Recall before each run:** Your application searches memory for the incoming message and adds the results to the agent's context, so the agent sees relevant memory without calling a tool.

If a memory pipeline writes your memory (see [Step 6](#step-6-create-a-memory-pipeline)), the agent only needs to recall memory. You can skip tools that save memory.

### OpenAI Agents SDK

The following example uses both patterns in a per-request copy of your agent:

- `memory_tools()` returns a `recall` tool that searches the user's memory and a `remember` tool that saves a fact. The tools are bound to one actor, so the model can't read or write another user's memory.
- `recalled_facts()` searches memory for the incoming message before the run and adds the results to the agent's instructions.

```python
from databricks.sdk import WorkspaceClient
from databricks_agentkit import AgentKitClient
from databricks_agentkit.openai import memory_tools, session_store

MEMORY_STORE = "support-agent-memory"
memory_store = AgentKitClient(WorkspaceClient()).memory_stores.get(MEMORY_STORE)

def recalled_facts(user_id: str, message: str) -> str:
    results = memory_store.search(actor_id=user_id, query=message, limit=5)
    return "\n".join(f"- {r.memory.content}" for r in results)

async def handle_message(user_id: str, conversation_id: str, message: str) -> str:
    instructions = agent.instructions  # Your agent's existing instructions, as a string.
    if facts := recalled_facts(user_id, message):  # Recall before the run.
        instructions += f"\n\nWhat you know about this user:\n{facts}"
    user_agent = agent.clone(
        instructions=instructions,
        tools=[*agent.tools, *memory_tools(user_id, store=MEMORY_STORE)],  # Memory tools.
    )
    session = session_store(conversation_id, actor=user_id, store=SESSION_STORE)
    result = await Runner.run(user_agent, message, session=session)
    return result.final_output
```

The recalled facts go into the instructions, not the input, so the session doesn't store them. To use only one pattern, drop the other: remove the `memory_tools()` line, or remove the `recalled_facts()` call. If you keep the tools, update your agent's instructions to tell it when to use them, for example: "Use recall to look up the user's preferences before you answer. Use remember to save durable facts that the user shares."

### LangGraph

The following example uses both patterns, and builds the agent for each request. The checkpointer is created one time and shared:

- `memory_tools()` returns a `recall` tool that searches the user's memory and a `remember` tool that saves a fact. The tools are bound to one actor, so the model can't read or write another user's memory.
- `recalled_facts()` searches memory for the incoming message before the run and adds the results to the system prompt.

```python
from databricks.sdk import WorkspaceClient
from databricks_agentkit import AgentKitClient
from langchain.agents import create_agent
from databricks_agentkit.langgraph import checkpointer, memory_tools, thread_config

MEMORY_STORE = "support-agent-memory"
memory_store = AgentKitClient(WorkspaceClient()).memory_stores.get(MEMORY_STORE)

def recalled_facts(user_id: str, message: str) -> str:
    results = memory_store.search(actor_id=user_id, query=message, limit=5)
    return "\n".join(f"- {r.memory.content}" for r in results)

async def handle_message(user_id: str, conversation_id: str, message: str) -> str:
    system_prompt = SYSTEM_PROMPT  # Tell the agent when to use recall and remember.
    if facts := recalled_facts(user_id, message):  # Recall before the run.
        system_prompt += f"\n\nWhat you know about this user:\n{facts}"
    agent = create_agent(
        model=model,
        tools=[*tools, *memory_tools(user_id, store=MEMORY_STORE)],  # Memory tools.
        system_prompt=system_prompt,
        checkpointer=checkpointer(store=SESSION_STORE),
    )
    result = await agent.ainvoke(
        {"messages": [{"role": "user", "content": message}]},
        config=thread_config(conversation_id, actor=user_id),
    )
    return result["messages"][-1].content
```

LangGraph adds the system prompt to each model call without saving it to graph state, so the checkpointer doesn't store the recalled facts. To use only one pattern, drop the other: remove the `memory_tools()` line, or remove the `recalled_facts()` call.

### Other frameworks

Search memory for the incoming message before each run, and pass the results to the agent as context. Search ranks entries by full-text relevance, so a query built from the user's own words works well.

```python
memory_store = client.memory_stores.get("support-agent-memory")

def recall(user_id: str, message: str) -> list[dict]:
    results = memory_store.search(actor_id=user_id, query=message, limit=5)
    if not results:
        return []
    facts = "\n".join(f"- {r.memory.content}" for r in results)
    return [{"role": "system", "content": f"What you know about this user:\n{facts}"}]
```

In `handle_message` from Step 4, add the recalled context to the agent's input. Don't append it to the session:

```python
reply = run_agent([*recall(user_id, message), *history, user_item])
```

To let the agent save memory itself, wrap the store's `search` and `add` operations as tools for your framework. See [Give your agent memory tools](<../managed_memory/02_Get_started.md#give-your-agent-memory-tools>).
