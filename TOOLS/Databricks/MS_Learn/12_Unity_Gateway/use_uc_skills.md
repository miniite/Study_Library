---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/use_uc_skills"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/uc-skills/use-uc-skills"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Discover and use Unity Gateway Skills

**Learn page** · `tutorial` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/uc-skills/use-uc-skills)

<!-- explainer:start -->
> **From Microsoft Learn** - Connect your coding agent to Unity Gateway Skills with the Unity Gateway CLI, then discover and use governed skills your team published to a Unity Catalog schema.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/uc-skills/use-uc-skills](https://learn.microsoft.com/en-us/azure/databricks/agents/uc-skills/use-uc-skills); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). Account admins can manage access to this feature from the account console **Previews** page. See  [Manage account-level previews](<../25_Administration/manage_previews.md#account>).

Connect your coding agent to the skills your team published to Unity Catalog, then discover and use them from any agent session. Everyone points at the same governed schemas, so you reuse what exists instead of rebuilding it. To author and publish your own skills, see [Create and share Unity Gateway Skills](<create_share_uc_skills.md>).

You use a skill one of two ways: download it to disk so it loads every session, or load it live from the Azure Databricks Skills MCP server to always get the latest published version.

## Requirements

- A Unity Catalog-enabled Azure Databricks workspace, and your [workspace URL](<../05_Workspace_UI/workspace_details.md>) (for example, `https://my-company.cloud.databricks.com`).
- Python 3.12+ and [uv](https://docs.astral.sh/uv/) on your machine (used to install the Unity Gateway CLI).
- An MCP-capable coding agent (MCP, the Model Context Protocol, is the open standard agents use to connect to tools).
- `USE CATALOG`, `USE SCHEMA`, and `READ VOLUME` on the skills you want to use. Your Azure Databricks admin grants these. If a command fails with a permission error, ask your admin for these on your team's schema.

## Connect to the Databricks skill registry

Install the [Unity Gateway CLI](https://github.com/databricks/unity-gateway) and use it to connect your coding agent to your Azure Databricks workspace's skill registry.

The Unity Gateway CLI signs you in to your workspace and registers the *Azure Databricks Skills MCP server* (`databricks-skill-registry`) that your agent uses to list, load, and download skills.

Tip

Have your agent install and connect the Unity Gateway CLI for you:

```
Install the :re[UG] CLI from its Git source and connect my coding agent to Databricks:

1. Run: uv tool install git+https://github.com/databricks/unity-gateway
2. Run: ug configure --agents <your-agent> --workspaces https://<workspace-host>
3. Run: ug skills

Use <your-agent> = my coding agent (claude, codex, gemini, opencode, or copilot) and
<workspace-host> = my workspace URL host (for example, my-company.cloud.databricks.com).
A browser will open during step 2 for me to sign in.
```

To do it yourself, run the same commands in your terminal:

```bash
uv tool install git+https://github.com/databricks/unity-gateway
ug configure --agents <your-agent> --workspaces https://<workspace-host>
ug skills
```

Replace `<your-agent>` with the name of the coding agent you use (for example, `claude`, `codex`, `gemini`, `opencode`, or `copilot`), and `<workspace-host>` with your workspace URL host. A browser opens during `ug configure` for you to sign in. Restart your agent afterward (`ug <your-agent>`) so it loads the new tools.

## Discover skills

Ask your agent in plain language; it calls the matching tool on the `databricks-skill-registry` MCP server. You only ever see skills you have permission to use.

List a schema to see every skill in it:

Tip

```
List the Databricks skills in acme.sql_skills.
```

The agent calls the `list_skills` MCP tool and reports what the schema holds.

## Use skills

There are three ways to use a skill you found:

- **Load a skill once**: for this session only. Nothing is saved. Best for a one-off.
- **Download a skill**: for every session. Downloads to disk so it loads automatically each session, and works offline. Best for the handful you use daily. Copies are point-in-time; re-download for updates.
- **Load a schema live**: always the latest. Scopes the MCP server to a whole schema so every skill in it stays available and current, with nothing stored locally. Best for a big, fast-changing set, but needs a connection.

In each case, the prompt is what you ask your agent, followed by the tool it calls or the command it runs.

### Load a skill once

Tip

```
Use acme.sql_skills.databricks-sql-guide to review this query.
```

The agent calls the `load_skill` MCP tool to load the skill's instructions into context, and `get_skill_files` if the skill bundles supporting files.

### Download a skill

Tip

```
Download acme.sql_skills.databricks-sql-guide with the :re[UG] CLI so I have it every session:
run ug skills add --names acme.sql_skills.databricks-sql-guide.
```

```bash
ug skills add --names acme.sql_skills.databricks-sql-guide                                  # one skill
ug skills add --names acme.sql_skills.databricks-sql-guide,acme.sql_skills.dbt-conventions  # several skills
ug skills add --location acme.sql_skills                                                     # a whole schema
```

`--names` takes a comma-separated list of fully-qualified `<catalog>.<schema>.<name>` skills. To download every skill in a schema instead, pass that `<catalog>.<schema>` to `--location`.

Restart your agent afterward (`ug <your-agent>`). Downloaded skills live in your local skills folders (`.claude/skills/` and `.agents/skills/`) and load every session. Try one without naming a command; the agent matches the task to the skill and follows it:

Tip

```
Using our SQL guide skill, write a query on samples.nyctaxi.trips for average fare by trip distance.
```

`samples.nyctaxi.trips` exists in every workspace, so this works with no setup.

Note

A downloaded skill is a point-in-time copy. Re-run the download for a newer version, or load the schema live (below) to always get the latest.

### Load a schema live (optional)

Scopes the Azure Databricks Skills MCP server to a schema so every skill in it is exposed as a *live tool*.

Tip

```
Load the skills in acme.sql_skills live so I always get the latest version:
run ug skills add --location acme.sql_skills --via mcp.
```

```bash
ug skills add --location acme.sql_skills --via mcp
```

Restart your agent afterward (`ug <your-agent>`) so the schema's skills load. Every skill in `acme.sql_skills` then appears as a live tool named `skill_acme.sql_skills.<skill>`. When a task matches a skill's description, the agent loads it on demand; publish a new version and everyone on the connection gets it immediately. This pairs well with a schema that a central team [keeps in sync from Git](<create_share_uc_skills.md#sync-a-git-skill-repository-to-a-uc-schema>).

Note

Live loading works on a whole schema at a time. You can't scope it to a single skill. To use just one skill without loading its whole schema, load it for a [one-off](#use-a-skill-in-the-current-session) instead.

For supported agents, the Unity Gateway CLI configures the connection to load live skills automatically. Other agents may expose their own "always load" (or equivalent) setting that you'll need to turn on.

## Reference

The Unity Gateway CLI is open source. For the full, current command reference, see the [Unity Gateway CLI repository](https://github.com/databricks/unity-gateway). The commands this tutorial uses appear inline in the steps above.

**Skills tools** (your agent calls these on the `databricks-skill-registry` MCP server once connected):

| Tool | Purpose |
| --- | --- |
| `list_skills` | List the skills in one schema |
| `load_skill` | Load a skill's instructions into the current session |
| `get_skill_files` | Fetch specific bundled files from a skill |

## Next steps

- [Skills support in Unity Gateway](<uc_skills.md>) for the concepts behind this tutorial.
- [Create and share Unity Gateway Skills](<create_share_uc_skills.md>) to publish your own.
- [Govern skills](<govern_skills.md>) for the privileges that control who can read and share skills.
