---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/cli/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/cli"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Get started with the Databricks CLI for Lakebase - Prerequisites

[← overview](<_index.md>) · [Quickstart: Create your first project →](<02_Quickstart_Create_your_first_proje.md>) · section 1/7 of [Get started with the Databricks CLI for Lakebase](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Get started with the Databricks CLI to manage Lakebase Postgres projects, branches, and computes
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/cli](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/cli); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Databricks CLI**: Install the Databricks CLI. See [Install the Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/install).
- **Workspace access**: You must have access to a Azure Databricks workspace where your Lakebase resource resides.

## Authenticate with Azure Databricks

Before running any CLI commands, authenticate with your Azure Databricks workspace:

```bash
databricks auth login --host https://your-workspace.cloud.databricks.com
```

Replace `https://your-workspace.cloud.databricks.com` with your actual workspace URL. This command opens a browser window for you to authenticate with your Azure Databricks account using OAuth.

Note

If you have multiple profiles, use the `--profile` flag to specify which one to use: `databricks postgres <command> --profile my-profile`. To view your configured profiles, run `databricks auth profiles`.

For more authentication options, see [Databricks authentication](<../../23_Developers/auth.md>).

## Get command help

The CLI provides built-in help for all commands. Use `--help` to see available commands and options.

Get an overview of all Postgres commands:

```bash
databricks postgres --help
```

The command displays all available commands, global flags, and information about resource naming conventions.

Get detailed help for a specific command:

```bash
databricks postgres create-project --help
```

This shows the command's purpose, required and optional parameters, usage examples, and available flags.
