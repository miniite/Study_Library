---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/create_share_uc_skills"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/uc-skills/create-share-uc-skills"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Create and share Unity Gateway Skills

**Learn page** · `tutorial` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/uc-skills/create-share-uc-skills)

<!-- explainer:start -->
> **From Microsoft Learn** - Develop a skill locally, publish it to a Unity Catalog schema, and share it so a teammate's agent can use it, under the same grants and audit as your Azure Databricks data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/uc-skills/create-share-uc-skills](https://learn.microsoft.com/en-us/azure/databricks/agents/uc-skills/create-share-uc-skills); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). Account admins can manage access to this feature from the account console **Previews** page. See  [Manage account-level previews](<../25_Administration/manage_previews.md#account>).

This tutorial is for skill authors and central teams who want to manage skills as governed Unity Catalog assets. You develop a skill locally, publish it to a Unity Catalog schema, and share it, so any teammate's agent can use it under the same grants and audit that govern the rest of your Azure Databricks data. To create and manage skills with the REST API, the Databricks CLI, or the SDKs instead, see the [Skills API and SDK reference](<skill_reference/_index.md>).

## Requirements

- A Unity Catalog-enabled Azure Databricks workspace, and your workspace URL (for example, `https://my-company.cloud.databricks.com`).
- Python 3.12+ and [uv](https://docs.astral.sh/uv/) on your machine (used to install the Unity Gateway CLI).
- An MCP-capable coding agent (MCP, the Model Context Protocol, is the open standard agents use to connect to tools).
- `USE SCHEMA` and `CREATE VOLUME` on the target schema. Your Azure Databricks admin grants these. See [Govern skills](<govern_skills.md#grant-access>) for the full model.

## Install and connect the Unity Gateway CLI

Install the [Unity Gateway CLI](https://github.com/databricks/unity-gateway) and use it to connect your coding agent to your Azure Databricks workspace's skill registry.

The Unity Gateway CLI signs you in to your workspace and registers the *Azure Databricks Skills MCP server* (`databricks-skill-registry`) that your agent uses to create and update skills.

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

## Develop a skill locally

A skill is just a folder: a `SKILL.md` file with instructions, plus any supporting files the agent should read.

In this tutorial you build a `databricks-sql-guide` skill: your team's conventions for writing Azure Databricks SQL, so every query an agent writes follows the same standards.

Tip

Have your agent draft the skill for you:

```
Draft a databricks-sql-guide skill in a local folder ./databricks-sql-guide. Create a SKILL.md
with our Databricks SQL conventions: snake_case naming, named CTEs over nested subqueries,
filter on partition columns, and avoid SELECT *. Give it a specific description that says what
it covers and when to use it.
```

The agent writes a folder like this:

```
databricks-sql-guide/
└── SKILL.md
```

A minimal `SKILL.md` has YAML frontmatter and instructions:

```markdown
---
name: databricks-sql-guide
description: Databricks SQL conventions for writing queries — use for any Databricks SQL authoring or review.
---

# Databricks SQL guide

- Use snake_case for table, column, and CTE names.
- Prefer named CTEs over nested subqueries.
- Always filter on partition columns when they exist.
- Never use `SELECT *`; list columns explicitly.
```

The `description` matters most: it is what agents match against when deciding whether to use a skill, so make it specific about *what* the skill covers and *when* to reach for it. Review the draft and refine it until it captures your conventions.

## Publish the skill to Unity Catalog

Publishing uploads your local folder to a Unity Catalog schema as a governed skill. You become the skill's **owner**, and it is private to you until you share it.

Tip

Have your agent publish it for you:

```
Publish my ./databricks-sql-guide folder to the acme.sql_skills schema in Databricks.
```

The agent calls the `create_skill` MCP tool to upload the folder and register the skill.

To change the skill later, edit the local folder and prompt the agent to update it from your folder. The agent calls `update_skill` on the same server.

## Share your skill

A published skill is private to you until you grant access. You share it from Catalog Explorer by granting `READ VOLUME`.

**Permissions required:** you must be the skill's owner or have `MANAGE` on it.

1. In your Azure Databricks workspace, click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Navigate to the schema that holds the skill, then select the skill.
3. Go to the **Permissions** tab.
4. Click **Grant**.
5. Enter the email address for a user or the name of a group.
6. Select `READ VOLUME`.
7. Click **OK**.

Recipients also need `USE CATALOG` on `acme` and `USE SCHEMA` on `sql_skills` to reach the skill. Grant those on the catalog and schema the same way. To revoke access later, select the grant on the **Permissions** tab and click **Revoke**.

Sharing a skill is a grant, not a copy: the recipient's agent reads the live skill under your grants and audit, so there is nothing to keep in sync. For the full privilege model, see [Govern skills](<govern_skills.md>).

Once shared, teammates find and use your skill from their own agents. See [Discover and use Unity Gateway Skills](<use_uc_skills.md>).

## Sync a Git skill repository to a UC schema

If your team keeps skills in a Git repository, you can publish them all to a schema automatically, so the schema tracks a branch of the repo.

Import the following notebook into your Azure Databricks workspace, set the `git_url`, `catalog`, `schema`, and `branch` widgets (and `git_credential_id` for a private repo), then run it on a schedule. It clones the repo, creates new skills, and updates changed ones; it never deletes, so a skill removed from the repo stays in the schema until you drop it. It runs with your workspace credentials and publishes as you.

#### Sync a Git repo of skills to a Unity Catalog schema

[Get notebook](https://docs.databricks.com/notebooks/source/agents/uc-skills/sync-git-skills-to-uc.html)

Once a schema is kept in sync this way, consumers can [load the whole schema live](<use_uc_skills.md#use-a-schemas-skills-live>) so their agents always get the latest published skills.

## Reference

The Unity Gateway CLI is open source. For the full, current command reference, see the [Unity Gateway CLI repository](https://github.com/databricks/unity-gateway). The commands this tutorial uses appear inline in the steps above.

**Skills tools** (your agent calls these on the `databricks-skill-registry` MCP server once connected):

| Tool | Purpose |
| --- | --- |
| `create_skill` / `update_skill` / `delete_skill` | Publish, update, or delete a skill |

To share a skill, grant `READ VOLUME` on it in Catalog Explorer. See [Share your skill](#share-your-skill).

## Next steps

- [Skills support in Unity Gateway](<uc_skills.md>) for the concepts behind this tutorial.
- [Discover and use Unity Gateway Skills](<use_uc_skills.md>) to bring published skills into your agent.
- [Govern skills](<govern_skills.md>) to set up governed schemas and manage the privilege model.
- [Skills API and SDK reference](<skill_reference/_index.md>) to automate skill management with the REST API, the Databricks CLI, and the SDKs.
