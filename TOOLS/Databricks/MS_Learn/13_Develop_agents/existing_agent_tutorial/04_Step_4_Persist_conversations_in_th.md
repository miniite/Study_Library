---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/existing_agent_tutorial/04_Step_4_Persist_conversations_in_th"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/existing-agent-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Add sessions and memory to an existing agent - Step 4: Persist conversations in the session store

[← Step 3: Choose actor and session IDs](<03_Step_3_Choose_actor_and_session_ID.md>) · [Step 5: Give the agent memory →](<05_Step_5_Give_the_agent_memory.md>) · section 4/8 of [Tutorial: Add sessions and memory to an existing agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Add Azure Databricks agent sessions, memory, and memory pipelines to an existing OpenAI Agents SDK, LangGraph, or custom Python agent with the AgentKit SDK.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/existing-agent-tutorial](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/existing-agent-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Conversation history is the ordered record of one conversation: the user's messages, the agent's replies, and any tool calls and results. A session store saves that history for each conversation, so the agent can reload it on the next request, even after a restart. Replace your agent's in-process conversation history with the session store that you created in Step 2.

The framework adapters plug into the interface that each framework already uses for session state, so your agent's model, tools, and prompts stay the same.

### OpenAI Agents SDK

The OpenAI Agents SDK reads and writes conversation history through a `Session` object. `session_store()` returns a `Session` backed by the managed session store. Pass it to `Runner.run`:

```python
from agents import Agent, Runner
from databricks_agentkit.openai import session_store

SESSION_STORE = "support-agent-sessions"

# Your existing agent, unchanged.
agent = Agent(name="Support agent", instructions="You help customers with their Databricks workspaces.")

async def handle_message(user_id: str, conversation_id: str, message: str) -> str:
    session = session_store(conversation_id, actor=user_id, store=SESSION_STORE)
    result = await Runner.run(agent, message, session=session)
    return result.final_output
```

On the first message of a conversation, the adapter creates the session. On every run, the SDK loads the conversation's history from the session and appends the new user message, model output, and tool items.

### LangGraph

LangGraph persists graph state through a checkpointer keyed by a thread ID. `checkpointer()` returns a checkpointer backed by the managed session store, and `thread_config()` maps a conversation and its user onto a thread:

```python
from langchain.agents import create_agent
from databricks_agentkit.langgraph import checkpointer, thread_config

SESSION_STORE = "support-agent-sessions"

# Your existing model and tools, unchanged, with the managed checkpointer added.
agent = create_agent(model=model, tools=tools, checkpointer=checkpointer(store=SESSION_STORE))

async def handle_message(user_id: str, conversation_id: str, message: str) -> str:
    result = await agent.ainvoke(
        {"messages": [{"role": "user", "content": message}]},
        config=thread_config(conversation_id, actor=user_id),
    )
    return result["messages"][-1].content
```

If your agent already uses a checkpointer, replace it with `checkpointer()`. If you build a `StateGraph` directly, pass the checkpointer to `compile()`. The checkpointer stores full graph state, including human-in-the-loop interrupts, so a paused run can resume after a restart.

Note

The checkpointer stores serialized graph checkpoints, which a memory pipeline doesn't read. To use a memory pipeline with a LangGraph agent, also [record a transcript](#langgraph-transcript).

### Other frameworks

For any other framework, or for direct model calls, read and append the conversation history with the AgentKit SDK. Store each message as `{"type": "message", "role": "user" | "assistant", "content": "<text>"}`. A memory pipeline distills user and assistant messages in this shape, and in the OpenAI Responses message shape with text content parts. It skips all other items, such as tool calls and tool results.

```python
from databricks.sdk import WorkspaceClient
from databricks_agentkit import AgentKitClient

client = AgentKitClient(WorkspaceClient())
session_store = client.session_stores.get("support-agent-sessions")

def start_conversation(user_id: str, conversation_id: str) -> None:
    session_store.add(actor_id=user_id, session_id=conversation_id)

def handle_message(user_id: str, conversation_id: str, message: str) -> str:
    session = session_store.get(conversation_id)
    if session.actor_id != user_id:
        raise PermissionError("This conversation belongs to a different user.")

    # Rebuild context from the stored history, oldest first.
    history = [item.data for item in session.list_items(order_by="create_time asc")]
    user_item = {"type": "message", "role": "user", "content": message}
    reply = run_agent([*history, user_item])  # Your framework or model call.

    session.append_items([user_item, {"type": "message", "role": "assistant", "content": reply}])
    return reply
```

Looking up a session by `session_id` isn't scoped to an actor, so check that the session belongs to the requesting user before you resume it.

Switching to the session store doesn't move conversations that your agent stored elsewhere. To carry an existing conversation over, append its items to a new session.
