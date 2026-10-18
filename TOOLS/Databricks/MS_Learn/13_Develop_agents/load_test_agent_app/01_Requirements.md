---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/load_test_agent_app/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/load-test-agent-app"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Load test your Databricks Apps agent - Requirements

[← overview](<_index.md>) · [AI-assisted setup (recommended) →](<02_AI_assisted_setup_recommended.md>) · section 1/4 of [Load test your Databricks Apps agent](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Load test your Databricks Apps agent to find the maximum queries per second (QPS) it can sustain before performance degrades.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/load-test-agent-app](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/load-test-agent-app); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- A Azure Databricks workspace with [Databricks Apps enabled](<../../19_Apps/databricks_apps.md>).
- An agent app deployed (or ready to deploy) on Databricks Apps using the OpenAI Agents SDK, LangGraph, or a custom framework. See [Run agents on Databricks Apps using the legacy agent server](<../author_agent/_index.md>).
- The Databricks CLI installed and authenticated. See [Install or update the Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install).
- Python 3.10+ with [`uv`](https://docs.astral.sh/uv/) package manager.
- (For the AI-assisted path) [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed.
- (For load tests longer than ~1 hour) A service principal with M2M OAuth credentials (`client_id` and `client_secret`). See [Authorize service principal access to Azure Databricks with OAuth](<../../23_Developers/oauth_m2m/_index.md>).
  - For short load tests (less than ~1 hour), your existing user (U2M) OAuth credentials from `databricks auth login` work fine. For longer tests, use M2M OAuth with a service principal — U2M tokens expire during long runs and cause mid-test failures. Creating a service principal requires workspace admin access.
