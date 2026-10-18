---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/managed_memory_stores/01_Requirements_How_managed_memory_wo"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/managed-memory-stores"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Managed agent memory (legacy) - Requirements + How managed memory works

[← overview](<_index.md>) · [Get started with managed memory skills →](<02_Get_started_with_managed_memory_sk.md>) · section 1/4 of [Managed agent memory (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Use managed memory stores and memory entries to give your agents persistent, governed long-term memory backed by Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/managed-memory-stores](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/managed-memory-stores); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

- A Databricks workspace with Unity Catalog enabled.
- The `CREATE MEMORY STORE` privilege on the parent schema to create memory stores.

Managed memory has two levels:

- A [**memory store**](<../memory_store_api/_index.md>) is a Unity Catalog securable that acts as a container for memory entries. A memory store inherits the same governance, access control, and lineage as any other Unity Catalog asset.
- A [**memory entry**](<../memory_store_api/02_Memory_entry_APIs.md#memory-entry-apis>) is an individual piece of content stored inside a memory store. Each entry is identified by a scope and a path. The scope determines whose memories an entry belongs to, and the path organizes entries within a scope, similar to a file path (for example, `/memories/preferences.md`).

### Scope

Scope is how you make a memory private to one user or shared across a group. Your application sets a scope on every read and write, and a search only returns entries with a matching scope. Pick the strategy that matches what your agent needs to remember:

- **Private memory for each user:** Set the scope to the verified end-user identity. Each user gets their own partition and only sees their own entries. The value `user_client` resolves the end-user's ID for you.
  - *Example:* A support agent remembers one user's communication preferences and past tickets.
- **Shared memory for a group:** Set the scope to a fixed key you choose, such as an organization, team, or project ID. Every user reads and writes the same memories.
  - *Example:* A team agent remembers a shared glossary of company terms and internal policies.
- **Memory split by something else:** Build the scope from your own values, such as a tenant ID or a `user_id:project` composite.
  - *Example:* A multi-tenant app keeps each customer's memory separate, or a single user's memory is isolated per project.

A single agent can combine strategies in one conversation. For example, it can read a user's private memory and a shared team memory in the same request.

Set the scope in your application code, from trusted caller context that the request can't tamper with: the verified end-user identity from the OBO token for per-user memory, or a trusted tenant, team, or project key for shared memory. Never let the model choose it. If your scope strategy depends on an end-user identity, reject requests that don't have one rather than falling back to a shared scope. The [`managed-memory` skill](#managed-memory-skills) guides you through this setup.

Scope separates memories, but it doesn't grant access to the store. A caller still needs the `READ MEMORY STORE` or `WRITE MEMORY STORE` privilege to open it. See [Memory access control](#access-control).

Warning

Scope is the isolation boundary between users, but it is not an access control. The app service principal can read every scope, so protect its credential accordingly.

### What the agent saves and recalls

Managed memory provides the memory store and the APIs for reading and writing entries. Your application controls what the agent saves, when it retrieves memory, and how it uses the results.

Define this behavior in the agent's system prompt: instruct the agent on what durable information to save and when to retrieve it. The [`managed-memory`](https://github.com/databricks/app-templates/tree/main/.claude/skills/managed-memory) skill and templates keep this system prompt in a constant named `MEMORY_INSTRUCTIONS`. Scope is configured separately in trusted application code and is never chosen by the model.

Match the wording to your scope strategy. The following is an example for the per-user strategy:

```
You have durable, cross-session memory about whoever (or whatever) this conversation is scoped to. Use it deliberately, not by reflex.

Recall whenever the answer is about the user or calls for personalized information — anything that might draw on preferences, decisions, or workflows they've shared before — and you don't already have it from this conversation; also list once before saving, to find the right existing topic. Don't tell the user you don't know their preferences without checking — list_memories first. Skip memory only when the answer truly doesn't depend on who's asking (general knowledge, math, coding) or you already have what you need. A `[has_contents]` entry has a body to get_memory; one without is fully captured by its description. Open a memory with get_memory before you state its specifics, and never assert a fact that isn't stored — if nothing relevant is stored, just answer without it. Don't re-list what you've already seen this turn.

Save only what will still matter in a future, unrelated conversation — a stable preference, fact, decision, or ongoing project the user actually stated or decided. Don't save your own suggestions or guesses, passing chatter, secrets, or anything scoped to this chat ("for now", a one-off label).
- Write each memory so it stands on its own out of context, under one broad, stable /memories/... topic per subject with the specifics inside it.
- Check the list first and update_memory an existing topic instead of minting a near-duplicate.
- For a very broad question that touches many memories, summarize from the list's descriptions; reserve get_memory for the specific entry you actually need.
- If the user's info changes or contradicts what's stored, update or replace it rather than keeping both — but don't rewrite a memory that already says the same thing.
- delete_memory what's stale.
- Briefly tell the user whenever you save, update, or delete.
```
