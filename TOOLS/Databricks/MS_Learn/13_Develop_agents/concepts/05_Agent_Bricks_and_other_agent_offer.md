---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/concepts/05_Agent_Bricks_and_other_agent_offer"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/concepts/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What is Agent Bricks? - Agent Bricks and other agent offerings on Azure Databricks

[← Agent development lifecycle](<04_Agent_development_lifecycle.md>) · [overview ↑](<_index.md>) · section 5/5 of [What is Agent Bricks?](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Agent Bricks is the Databricks agent developer platform. Learn the components of an agent and how Agent Bricks deploys, connects, observes, and governs them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/concepts/](https://learn.microsoft.com/en-us/azure/databricks/agents/concepts/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **[Genie One](<../../11_Genie/genie_one/_index.md>)**: The Azure Databricks experience for business users to ask questions about data in natural language, view dashboards, and use apps, without writing code. A custom agent built on Agent Bricks can call Genie One as a tool. To add it to an Agent Bricks CLI project, run `agentbricks tools add genie-one`.
- **[Genie Agents](<../../11_Genie/genie_agents.md>)**: A low-code way to build agents that answer questions over your tables and documents. Use Genie Agents when you don't need custom agent code. Your custom agents can also call Genie Agents as tools.
- **[Omnigent](<../../14_Agent_meta_harness_Omnigent/omnigent.md>)**: A meta-harness for composing and collaborating with agents, such as combining coding agents. You can use Omnigent to develop custom agents that run on Agent Bricks.
- **Legacy agent builders**: Earlier products, such as [Knowledge Assistant](<../knowledge_assistant/_index.md>) and [Supervisor Agent](<../multi_agent_supervisor/_index.md>), are no longer recommended for new agents. See [Legacy agent offerings](<../legacy.md>).

## Additional resources

- [Agent Bricks quickstart](<../quickstart.md>): Build and deploy your first agent with the Agent Bricks CLI.
- [Deploy agents on Azure Databricks](<../deploy.md>): Learn how agents are deployed and served.
- [What is agent observability and quality?](<../agent_observability_and_quality.md>): Trace, evaluate, and monitor your agent.
- [AI on Databricks](https://www.databricks.com/product/artificial-intelligence): Use cases, customers, and other resources.
- [Agent Bricks FAQ](<../faq.md>): Answers to common questions about Agent Bricks.
