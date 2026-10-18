---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/productionize_agent"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/productionize-agent"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Productionize your Databricks Apps agent

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/productionize-agent)

<!-- explainer:start -->
> **From Microsoft Learn** - Productionize your Databricks Apps agent: automate deploys, load test capacity, and govern LLM usage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/productionize-agent](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/productionize-agent); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Once you've [authored an agent](<author_agent/_index.md>) and deployed it on Databricks Apps, take it to production in this order:

| Page | Description |
| --- | --- |
| [1. Set up CI/CD for your Databricks Apps agent](<cicd_agent_app.md>) | Automate Databricks Apps deploys from GitHub Actions. Uses workload identity federation (no long-lived secrets) and a starter workflow shipped in the agent templates. |
| [2. Load test your Databricks Apps agent](<load_test_agent_app/_index.md>) | Find the maximum QPS your agent can sustain. Run a ramp-to-saturation load test against a mock-LLM build of your agent to isolate Databricks Apps infrastructure throughput from model latency. |
| [3. Govern LLM usage with Unity Gateway](<author_agent/_index.md>) | Route LLM calls through Unity Gateway. Centralize permissions, attribute cost per app, swap models, and inspect or replay traffic without modifying agent code. |

For generic Databricks Apps CI/CD that isn't agent-specific, see [CI/CD for Databricks Apps with GitHub Actions](<../19_Apps/cicd_github_actions/_index.md>).
