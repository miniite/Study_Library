---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/concepts/02_Challenges_of_building_agents_in_p"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/concepts/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is Agent Bricks? - Challenges of building agents in production

[← Components of an agent](<01_Components_of_an_agent.md>) · [How Agent Bricks addresses these challenges →](<03_How_Agent_Bricks_addresses_these_c.md>) · section 2/5 of [What is Agent Bricks?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Agent Bricks is the Databricks agent developer platform. Learn the components of an agent and how Agent Bricks deploys, connects, observes, and governs them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/concepts/](https://learn.microsoft.com/en-us/azure/databricks/agents/concepts/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A prototype agent can run on a laptop in an afternoon. Running agents reliably for real users is harder. Teams that build agents on their own often spend most of their time assembling and operating infrastructure instead of improving the agent. The common challenges fall into five areas:

- **Model access**: Teams need to choose among frontier and open models, switch or upgrade models without rewriting code, and get enough capacity at production scale, all while controlling cost and access.
- **Compute**: Agents need compute that scales with traffic, keeps long-running work alive through restarts and failures, and isolates each session. Agents that write and run code need a secure place to run it.
- **Context**: Agents give better answers when they have the right data at the right time. That requires durable conversation state, memory that persists across sessions, and secure access to business data and tools without copying data or sharing credentials.
- **Quality**: Agents produce open-ended, non-deterministic output, so "good" is hard to define and measure. Without tracing and evaluation, teams can't debug failures, prove quality to stakeholders, or catch regressions in production.
- **Governance and control**: Agents act on data and call external services. Without unified permissions, policies, and usage tracking, organizations risk data leakage, compliance gaps, unauthorized use, and unexpected costs. Teams also want to avoid locking their agents into one model provider or cloud.
