---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/load_test_agent_app"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/load-test-agent-app"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Load test your Databricks Apps agent

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/load-test-agent-app)

<!-- explainer:start -->
> **From Microsoft Learn** - Load test your Databricks Apps agent to find the maximum queries per second (QPS) it can sustain before performance degrades.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/load-test-agent-app](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/load-test-agent-app); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Load testing finds the maximum queries per second (QPS) your Databricks Apps agent can sustain before performance degrades. This page shows you how to do the following:

1. Deploy a mock version of your agent to isolate infrastructure throughput from LLM latency.
2. Run a ramp-to-saturation load test with [Locust](https://locust.io/).
3. Analyze results with an interactive dashboard.

You can follow the AI-assisted path using a Claude Code skill, or set up each step manually.



## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [AI-assisted setup (recommended)](<02_AI_assisted_setup_recommended.md>)
3. [Manual setup](<03_Manual_setup.md>)
4. [Benchmark reference run on synthetic data](<04_Benchmark_reference_run_on_synthet.md>)
