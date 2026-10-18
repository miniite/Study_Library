---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/managed_memory_stores/02_Get_started_with_managed_memory_sk"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/managed-memory-stores"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Managed agent memory (legacy) - Get started with managed memory skills

[← Requirements + How managed memory works](<01_Requirements_How_managed_memory_wo.md>) · [Create and use a memory store manually →](<03_Create_and_use_a_memory_store_manu.md>) · section 2/4 of [Managed agent memory (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Use managed memory stores and memory entries to give your agents persistent, governed long-term memory backed by Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/managed-memory-stores](https://learn.microsoft.com/en-us/azure/databricks/agents/agent-memory/managed-memory-stores); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The easiest way to add managed memory to an agent is the [`managed-memory`](https://github.com/databricks/app-templates/tree/main/.claude/skills/managed-memory) Claude Code skill. The skill handles all the setup for you and works with both the OpenAI Agents SDK and LangGraph.

Get the skill into your project one of two ways:

### Start from a template

The skill ships inside the [Databricks app templates](https://github.com/databricks/app-templates). Scaffold a new agent from one of the agent templates, find the skill under `.claude/skills/managed-memory/`.

1. Clone the templates repository:

   ```bash
   git clone https://github.com/databricks/app-templates.git
   ```
2. Browse the [`app-templates`](https://github.com/databricks/app-templates), select an agent template to start from. For example, to use the OpenAI Agents SDK template:

   ```bash
   cd app-templates/agent-openai-agents-sdk
   ```

   Note

   For "advanced" app templates, after you deploy, you must grant the app service principal Lakebase Postgres privileges otherwise session setup will return a `502` error.
3. Once the skill is in your project, describe what you want and your coding assistant takes care of the rest:

   Tip

   ```
   Add Databricks managed long-term memory to my agent.
   ```

### Add the skill to an existing project

If you already have an agent project, add the skill to it.

1. Create the skills directory if it doesn't exist:

   ```bash
   mkdir -p .claude/skills/managed-memory
   ```
2. Download the [`SKILL.md`](https://github.com/databricks/app-templates/blob/main/.claude/skills/managed-memory/SKILL.md) file from the [`managed-memory` skill directory](https://github.com/databricks/app-templates/tree/main/.claude/skills/managed-memory) and save it to `.claude/skills/managed-memory/`.
3. Once the skill is in your project, describe what you want and your coding assistant takes care of the rest:

   Tip

   ```
   Add Databricks managed long-term memory to my agent.
   ```
