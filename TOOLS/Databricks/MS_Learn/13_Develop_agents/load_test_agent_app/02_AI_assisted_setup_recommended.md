---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/load_test_agent_app/02_AI_assisted_setup_recommended"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/load-test-agent-app"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Load test your Databricks Apps agent - AI-assisted setup (recommended)

[← Requirements](<01_Requirements.md>) · [Manual setup →](<03_Manual_setup.md>) · section 2/4 of [Load test your Databricks Apps agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Load test your Databricks Apps agent to find the maximum queries per second (QPS) it can sustain before performance degrades.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/load-test-agent-app](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/load-test-agent-app); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you use Claude Code, the `/load-testing` skill automates the workflow. It reads your agent code, generates a mock, creates load testing scripts, and walks you through deployment.

Tip

Tell Claude Code to do it for you:

```
Clone https://github.com/databricks/app-templates and run the /load-testing skill against the {your-template} template.
```

Or follow the steps below.

### Step 1: Clone an agent template

The `/load-testing` skill is included in the [databricks/app-templates](https://github.com/databricks/app-templates) repository, both as the top-level `agent-load-testing` skill and pre-synced into every individual agent template. If you already have a project from `app-templates`, you already have the skill.

Clone the repo and change into the template directory for the agent you want to load test:

```bash
git clone https://github.com/databricks/app-templates.git
cd app-templates/{your-template}
```

### Step 2: Run the load testing skill

In Claude Code, run:

```text
/load-testing
```

The skill interactively walks you through the following steps. You can skip mocking to test your real agent, or skip deployment if your apps are already running.

1. **Gathering parameters**: asks about your deployment status, compute sizes, worker configurations, and OAuth credentials.
2. **Creating load test scripts**: generates `locustfile.py`, `run_load_test.py`, and `dashboard_template.py` tailored to your project.
3. **Mocking your LLM**: creates a mock client specific to your SDK (OpenAI Agents SDK, LangGraph, or custom) that replaces real LLM calls with configurable streaming delays.
4. **Deploying test apps**: guides you through deploying multiple app configurations with different compute sizes and worker counts.
5. **Running tests**: executes the load test with M2M OAuth authentication and ramp-to-saturation.
6. **Generating results**: produces an interactive HTML dashboard with QPS, latency, and failure metrics.
