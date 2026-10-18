---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/coding_agent_mcp_skills/03_Add_skills"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-mcp-skills"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Add tools and skills - Add skills

[← Other MCP clients](<02_Other_MCP_clients.md>) · [overview ↑](<_index.md>) · section 3/3 of [Add tools and skills](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Add governed MCP servers and Unity Gateway skills to your coding agent with the Unity Gateway CLI, or configure them manually.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-mcp-skills](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-mcp-skills); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use skills in two ways:

- **Download skills:** Your agent discovers and uses local skill files through its native skill workflow.
- **Use skills through MCP:** Your agent retrieves instructions from the published skill registry when it uses a skill, without local files to manage.

### Download skills

```bash
ug skills add
```

Select the skills to download in the picker.

`ug` downloads each complete skill folder, including `SKILL.md` and supporting files, into both `~/.claude/skills/` and `~/.agents/skills/`. Ask your agent to use the skill by name. See your [agent's guide](<../coding_agent_supported_agents.md>) for its skill commands.

To download specific skills, use their full Unity Catalog names:

```bash
ug skills add --names "<catalog>.<schema>.<skill-name>"
```

To download all skills in a schema:

```bash
ug skills add --location "<catalog>.<schema>"
```

Both options accept comma-separated names. Use `--names` or `--location` in a command, not both. Re-run the same command to fetch updates; `ug` prompts before overwriting existing skill folders.

Downloading also enables the skill registry's discovery and loading tools, without changing schemas already connected through MCP.

### Download skills into a project

From your project directory, run:

```bash
ug skills add --path "$PWD"
```

Choose your skills. `ug` writes them under the project's `.claude/skills/` and `.agents/skills/` directories. You can also combine `--path` with `--names` or `--location`.

`--path` must point to an existing, absolute project directory. Use project downloads with `ug gemini`, which uses a separate home directory for agent settings.

### Connect to published skills through MCP

To choose schemas whose skills your agent can use through MCP:

```bash
ug skills add --via mcp
```

Select the schemas in the picker. To specify a schema directly:

```bash
ug skills add --location "<catalog>.<schema>" --via mcp
```

`ug` adds these schemas to the skill registry connection, keeping any already connected. You cannot combine `--via mcp` with `--path` or `--names`.

In your agent, ask it to use a published skill:

```text
Use <catalog>.<schema>.<skill-name> to review this query.
```

You can also ask the agent to list skills in a schema. Skills loaded through MCP might not appear in the agent's native skill menu.

### List skills

```bash
ug skills list
```

### Remove skills

To select downloaded skills for removal:

```bash
ug skills remove
```

To remove a particular skill from your current project:

```bash
ug skills remove --names "<catalog>.<schema>.<skill-name>" --path "$PWD"
```

Use `--location "<catalog>.<schema>"` instead of `--names` to remove all downloads from a schema. Without `--path`, removal includes copies downloaded by `ug` across your user and project directories. Published skills remain in Unity Catalog.

To remove a schema from the live MCP connection:

```bash
ug skills remove --location "<catalog>.<schema>" --via mcp
```

Omit `--location` to choose schemas in a picker. Removing a schema leaves downloaded files and the registry's discovery tools in place.

## Next steps

- [ug CLI reference](<../coding_agent_ug_cli.md>)
- [Supported coding agents](<../coding_agent_supported_agents.md>)
