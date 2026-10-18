---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/managed_memory_stores/04_Add_memory_to_an_agent_with_conver"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/managed-memory-stores"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Managed agent memory (legacy) - Add memory to an agent with conversations

[← Create and use a memory store manually](<03_Create_and_use_a_memory_store_manu.md>) · [overview ↑](<_index.md>) · section 4/4 of [Managed agent memory (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Use managed memory stores and memory entries to give your agents persistent, governed long-term memory backed by Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/managed-memory-stores](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/managed-memory-stores); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The REST workflow above calls the memory store and entry APIs directly. When you build an agent on a Azure Databricks model serving endpoint, connect a memory store to a *conversation* with the OpenAI-compatible client in the [`databricks-openai`](https://pypi.org/project/databricks-openai/) SDK instead.

A conversation is OpenAI-compatible conversation state — the running history of messages and tool calls — backed by a memory store and pinned to a single scope. Reuse the same conversation across requests to give the agent memory of earlier turns.

1. Bind an existing memory store and a scope to a new conversation. `memory_store.name` is the three-level name of the store, and `scope` partitions the conversation's state, typically by end user:

   ```python
   from databricks.sdk import WorkspaceClient
   from databricks_openai import DatabricksOpenAI

   workspace_client = WorkspaceClient()
   user_id = str(workspace_client.current_user.me().id)

   client = DatabricksOpenAI(workspace_client=workspace_client, use_ai_gateway=True)

   conversation = client.conversations.create(
       extra_body={
           "memory_store": {"name": "main.default.support_agent_memory"},
           "scope": {"kind": "user", "value": user_id},
       },
   )
   ```
2. Pass the conversation ID to `responses.create`. The agent reads and writes the conversation's state in the bound memory store under that scope:

   ```python
   response = client.responses.create(
       model="databricks-gpt-5-2",
       conversation=conversation.id,
       input=[{"type": "message", "role": "user", "content": "What is the average NYC taxi price?"}],
       stream=True,
   )

   for event in response:
       if event.type == "response.output_text.delta":
           print(event.delta, end="", flush=True)
   ```
3. Reuse the **same** conversation ID on later requests so the agent remembers earlier turns. Do not create a new conversation per turn:

   ```python
   followup = client.responses.create(
       model="databricks-gpt-5-2",
       conversation=conversation.id,
       input=[{"type": "message", "role": "user", "content": "Restate the average taxi price you found, and how it was calculated."}],
       stream=True,
   )

   for event in followup:
       if event.type == "response.output_text.delta":
           print(event.delta, end="", flush=True)
   ```

For the conversation endpoints and request fields, see [Conversation APIs](<../memory_store_api/03_Conversation_APIs.md#conversation-apis>).

## Memory access control

Memory stores are Unity Catalog securables. The following privileges control access:

| Privilege | Applies to | Description |
| --- | --- | --- |
| `CREATE MEMORY STORE` | Parent schema | Create new memory stores under a schema. |
| `READ MEMORY STORE` | Memory store | Read a memory store's metadata and its entries. |
| `WRITE MEMORY STORE` | Memory store | Create, update, and delete memory entries in a store. |
| `MANAGE` | Memory store | Update or delete the memory store itself. Grant permissions to other users. |
| `USE SCHEMA` | Parent schema | List memory stores in a schema. |

## Implement short-term memory

The memory entry APIs provide long-term memory as tools for your agent to use. To give your agent managed short-term memory in a session, Databricks recommends binding your memory store to a [conversation](#add-memory-to-an-agent-with-conversations). You can also:

- Keep your agent framework's session memory, such as the OpenAI `session=` parameter or a LangGraph checkpointer.
- Use [agent sessions](<../managed_sessions/_index.md>) for the conversation history store.

## Security recommendations

Azure Databricks provides the governed store, encryption, isolation primitives, and audit trail. As the app developer, Databricks recommends the following:

- Use the per-user scope default (`user_client`) unless you have a deliberate reason to partition differently (for example, per-project or per-account memory).
- Grant least privilege: only your agent's service principal needs `WRITE MEMORY STORE`. Grant `READ MEMORY STORE` narrowly, and avoid broad grants to human users or large groups.
- Protect the app service principal credential: it is the key to the store's data plane. Treat it like any high-value service credential — use short-lived tokens, avoid logging it, and add SSRF defenses to your app.

## Limitations

- Memory entries provide long-term memory only. For conversation history, see [agent sessions](<../managed_sessions/_index.md>).
- Memory stores and entries are created and managed through the Unity Catalog REST API only; there is no Python SDK for these APIs. To use a memory store from an agent, connect it to a conversation with the OpenAI-compatible client. See [Add memory to an agent with conversations](#add-memory-to-an-agent-with-conversations).

## Next steps

- [Memory API reference](<../memory_store_api/_index.md>)
