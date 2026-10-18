---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/stateful_agents"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/stateful-agents"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Agent memory and sessions

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/stateful-agents)

<!-- explainer:start -->
> **From Microsoft Learn** - Databricks provides two managed stores for agent state: sessions for one interaction's state, and memory for durable knowledge recalled across conversations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/stateful-agents](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/stateful-agents); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To hold context, an agent needs two kinds of state: the state of the interaction it is handling right now, and the durable knowledge it carries from one conversation to the next. Azure Databricks provides a fully managed store for each, both backed by [Lakebase](<../08_Lakebase_Postgres/projects.md>) and usable from agents built on any framework:

- [**Agent sessions**](<managed_sessions/_index.md>) store an agent's session state: the state an agent or framework keeps for one interaction. Most commonly this is the conversation history (the ordered transcript of messages, tool calls, and results), but it can be any state a framework persists, such as a LangGraph graph. The agent reads it at the start of a turn and appends to it as the interaction runs.
- [**Agent memory**](<managed_memory/_index.md>) stores durable facts, preferences, and decisions that an agent recalls in later, separate conversations, retrieved by semantic search.

To build a new agent with sessions and memory already set up, follow the [Agent Bricks quickstart](<quickstart.md>). To add sessions and memory to an agent that you already built, follow [Tutorial: Add sessions and memory to an existing agent](<existing_agent_tutorial/_index.md>).

## How sessions and memory relate

![An agent reads and appends to a session store for the current conversation, and recalls and saves durable facts to a memory store that spans conversations. A memory pipeline reads sessions from the session store and distills them into the memory store.](<../_media/agent_sessions_memory_relationship_21c93_f0dfbf.svg>)

**Sessions** are scoped to one interaction: the working state the agent replays to continue that interaction, such as its conversation transcript. A session grows within the interaction and is complete on its own.

**Memories** are scoped to a subject, not an interaction: the durable facts that should still matter in a future, unrelated conversation, such as a user's stable preferences, a past decision, or an ongoing project. The agent recalls them whenever they are relevant, regardless of which conversation surfaced them.

**Memory pipelines** distill sessions into memories. A [memory pipeline](<memory_pipelines/_index.md>) reads the conversations in a session store, extracts the durable facts, and writes them to a memory store, on demand or on a schedule. Use one to build memory from conversation history without adding memory-writing tools to your agent.

Sessions and memories connect at the point where something in a conversation is worth keeping. A memory pipeline, your agent, or your application distills the durable facts out of a session and writes them to memory. The session is later cleared or ages out, but the memory persists. This is why the stores are independent: deleting a session, or an entire session store, does not delete memory retained in a memory store.

Use both together for most use cases: sessions give the agent continuity within a conversation, and memory gives it continuity across conversations. You can also use either on its own. Use sessions alone when you only need in-interaction state, or memory alone when your framework already manages session state.

### How these concepts map to memory research

Azure Databricks memory research describes the same architecture with different terms. The session store holds *episodic memory*, the raw record of each session. The memory store holds *derived memory*, the facts and workflows distilled from those sessions. A memory pipeline is the offline *dreaming* process that distills episodic memory into derived memory and consolidates it over time.

## Choose where to start

| Option | Use it to |
| --- | --- |
| [Agent Bricks quickstart](<quickstart.md>) | Build and deploy a new agent with the Agent Bricks CLI, with sessions and memory already set up. |
| [Tutorial: Add sessions and memory to an existing agent](<existing_agent_tutorial/_index.md>) | Connect an agent that you already built to a session store, a memory store, and a memory pipeline, step by step. |
| [Agent sessions](<managed_sessions/_index.md>) | Persist and resume an agent's session state so an interaction survives restarts, and rebuild full context (including messages, tool calls, and reasoning) on a follow-up. |
| [Agent memory](<managed_memory/_index.md>) | Remember a user's preferences, facts, and decisions across separate conversations, and personalize responses with what the agent learned earlier. |
| [Agent memory pipelines](<memory_pipelines/_index.md>) | Distill long-term memories from the conversations in a session store, on demand or on a schedule, without adding memory-writing tools to your agent. |

## Legacy approaches

The following earlier approach to agent memory is legacy and not recommended for new agents:

- [Managed agent memory (legacy)](<managed_memory_stores/_index.md>): the earlier managed memory store, governed by Unity Catalog.
