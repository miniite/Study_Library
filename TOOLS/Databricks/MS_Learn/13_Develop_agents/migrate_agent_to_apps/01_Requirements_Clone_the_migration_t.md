---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/migrate_agent_to_apps/01_Requirements_Clone_the_migration_t"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/migrate-agent-to-apps"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate an agent from Model Serving to Databricks Apps - Requirements + Clone the migration template

[← overview](<_index.md>) · [Manual migration →](<02_Manual_migration.md>) · section 1/2 of [Migrate an agent from Model Serving to Databricks Apps](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Migrate your agent from a Model Serving endpoint to Databricks Apps for full control over agent code, configuration, and deployment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/migrate-agent-to-apps](https://learn.microsoft.com/en-us/azure/databricks/agents/custom-agents/migrate-agent-to-apps); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

- An existing agent deployed on a Model Serving endpoint.
- The Databricks CLI installed and authenticated. See [Install or update the Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install).
- Python 3.11 or later.
- The `uv` package manager. See [uv installation](https://docs.astral.sh/uv/getting-started/installation/).
- Databricks Apps enabled in your workspace. See [Set up your Databricks Apps workspace and development environment](<../../19_Apps/configure_env.md>).

The [migration template](https://github.com/databricks/app-templates/tree/main/agent-migration-from-model-serving) provides the scaffolding for developing and deploying an agent on Databricks Apps, along with [agent skill](https://learn.microsoft.com/en-us/azure/databricks/agent-skills/) files that teach AI coding assistants how to perform each migration step.

Clone the template and go to the folder:

```bash
git clone https://github.com/databricks/app-templates.git
cd app-templates/agent-migration-from-model-serving
```

The template folder contains:

- `AGENTS.md`: Instructions for AI coding assistants describing the migration workflow
- `skills/`: Skill files for each migration step, executed in sequence by the assistant
- `agent_server/`: The scaffolding of the target Databricks Apps agent with placeholder code for the `@invoke()` and `@stream()` handlers
- `databricks.yml`: A Declarative Automation Bundles configuration template with placeholder resource declarations

## AI-assisted migration (recommended)

AI-assisted migration is the recommended way to use this template. An AI coding assistant reads `AGENTS.md` and the skill files and automatically handles the code and configuration changes.

1. Open the template folder in an AI coding assistant such as Cursor, GitHub Copilot, or Claude.
2. Ask the assistant to perform the migration by providing your endpoint name:

```prompt
"Migrate my Model Serving endpoint `my-agent-endpoint` to a Databricks App"
```

1. The assistant generates a migration plan and executes each step:


