---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/existing_agent_tutorial/03_Step_3_Choose_actor_and_session_ID"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/existing-agent-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Add sessions and memory to an existing agent - Step 3: Choose actor and session IDs

[← Step 2: Create a session store and a memory store](<02_Step_2_Create_a_session_store_and.md>) · [Step 4: Persist conversations in the session store →](<04_Step_4_Persist_conversations_in_th.md>) · section 3/8 of [Tutorial: Add sessions and memory to an existing agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Add Azure Databricks agent sessions, memory, and memory pipelines to an existing OpenAI Agents SDK, LangGraph, or custom Python agent with the AgentKit SDK.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/existing-agent-tutorial](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/existing-agent-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Every call that your agent makes to the stores carries two identifiers:

- **`actor_id`** identifies whose conversations and memories they are. Both stores use it, and a memory pipeline writes each actor's memories under the same `actor_id` as that actor's sessions, so the agent recalls distilled memories only when the two match.
- **`session_id`** identifies one conversation, so that a follow-up request resumes it.

For this tutorial, use `test-user` as the `actor_id` and `conversation-1` as the `session_id`. The `handle_message` functions in the following steps take them as `user_id` and `conversation_id`.

In production, set `actor_id` in application code from trusted request context, such as the verified identity of the signed-in user, and never let the model or a user's message choose it. To share memory across a team or isolate tenants, see [Partition and secure memory](<../managed_memory/03_Partition_and_secure_memory.md#partition-and-secure-memory>). For `session_id`, use your app's existing conversation or thread ID, or generate a UUID when a conversation starts.
