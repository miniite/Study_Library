---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/migrate_agent_to_apps"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/migrate-agent-to-apps"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate an agent from Model Serving to Databricks Apps

**Learn page, split into 2 sections** · `upgrade-and-migration-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/migrate-agent-to-apps)

<!-- explainer:start -->
> **From Microsoft Learn** - Migrate your agent from a Model Serving endpoint to Databricks Apps for full control over agent code, configuration, and deployment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/migrate-agent-to-apps](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/migrate-agent-to-apps); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Migrate an existing agent from a Model Serving endpoint to Databricks Apps.

Databricks recommends [authoring agents on Databricks Apps](<../author_agent/_index.md>) since it provides the following advantages over Model Serving:

- **Rapid iteration**: Iterate on agent code and deployment configuration in seconds, with local debugging and full transparency into logs and agent behavior.
- **Git-based versioning and CI/CD**: Package and version modular Python agent code with Git, and deploy with Declarative Automation Bundles.
- **AI coding assistant support**: Use AI coding assistants to develop and migrate your agent locally.
- **Scalable async agents**: Build asynchronous agents with native Python async patterns for higher concurrency.
- **Flexible server customization**: Use any framework or stack, add custom routes and middleware, and configure user and agent authentication to LLM endpoints and tools.
- **MLflow tracing**: Use MLflow git-based logged models and real-time tracing to monitor agent behavior.
- **Built-in chat UI**: Conversational agent templates include a ready-to-use chat interface with streaming, authentication, and persistent history.

## Sections (read in order)

1. [Requirements + Clone the migration template](<01_Requirements_Clone_the_migration_t.md>)
2. [Manual migration](<02_Manual_migration.md>)
