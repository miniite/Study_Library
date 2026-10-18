---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/coding_agent_codex/04_Add_skills"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-codex"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect Codex - Add skills

[← Add MCP tools](<03_Add_MCP_tools.md>) · [Troubleshooting →](<05_Troubleshooting.md>) · section 4/5 of [Connect Codex](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Connect the Codex CLI and the ChatGPT desktop app to Unity Gateway to route requests through governed Azure Databricks models, MCP tools, and skills.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-codex](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-codex); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Use the Unity Gateway CLI

Run the interactive picker:

```bash
ug skills add
```

Or download a specific published skill:

```bash
ug skills add --names <catalog>.<schema>.<skill-name>
```

Restart Codex or the desktop app. Downloaded skills are available locally in `~/.agents/skills/`. Re-run the download to get an updated version.

To expose a schema's skills through MCP instead, run:

```bash
ug skills add --location "<catalog>.<schema>" --via mcp
```

### Connect the skill registry manually

Add the following to `~/.codex/config.toml`:

```toml
[mcp_servers.databricks-skill-registry]
url = "https://<workspace-hostname>/ai-gateway/skills/"
http_headers = { Authorization = "Bearer <databricks-pat>" }
```

Replace the hostname and token. Keep the trailing slash in the URL. Restart Codex and ask it to use a published skill, such as `Use <catalog>.<schema>.<skill-name> to review this query.`

The registry loads skill instructions through MCP. To install skill files you already have, place the complete skill folder, including `SKILL.md` and bundled files, in `~/.agents/skills/`.

Unity Gateway skills are in Beta. See [Govern skills](<../govern_skills.md>) for enablement and permissions.
