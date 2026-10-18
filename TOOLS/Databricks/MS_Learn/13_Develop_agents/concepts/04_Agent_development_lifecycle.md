---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/concepts/04_Agent_development_lifecycle"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/concepts/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is Agent Bricks? - Agent development lifecycle

[← How Agent Bricks addresses these challenges](<03_How_Agent_Bricks_addresses_these_c.md>) · [Agent Bricks and other agent offerings on Azure Databricks →](<05_Agent_Bricks_and_other_agent_offer.md>) · section 4/5 of [What is Agent Bricks?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Agent Bricks is the Databricks agent developer platform. Learn the components of an agent and how Agent Bricks deploys, connects, observes, and governs them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/concepts/](https://learn.microsoft.com/en-us/azure/databricks/agents/concepts/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Building a production agent is iterative. The following steps describe a typical lifecycle.

1. **Define the use case and success criteria**: Agree on what the agent should do, who uses it, and how you measure quality, cost, and latency. Collect example requests and expected answers early.
2. **Build an initial agent**: Start with the least complex design that works. Connect the agent to models, MCP servers, and skills through Unity Gateway, and run it locally.
3. **Evaluate and iterate on quality**: Use traces to debug behavior, build an evaluation dataset from real requests and expert feedback, and run evaluations to measure the effect of each change to prompts, tools, or models.
4. **Deploy**: Deploy the agent server to the agent runtime, with the stores, tools, and permissions that the agent needs.
5. **Monitor and improve in production**: Monitor quality with production traces and scorers, collect user feedback, and feed what you learn back into evaluation.
