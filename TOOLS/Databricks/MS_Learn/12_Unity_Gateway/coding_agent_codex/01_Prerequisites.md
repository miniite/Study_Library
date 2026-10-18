---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/coding_agent_codex/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-codex"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect Codex - Prerequisites

[← overview](<_index.md>) · [Configure models manually →](<02_Configure_models_manually.md>) · section 1/5 of [Connect Codex](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Connect the Codex CLI and the ChatGPT desktop app to Unity Gateway to route requests through governed Azure Databricks models, MCP tools, and skills.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-codex](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-codex); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You need your Azure Databricks workspace URL and access to the models, MCPs, and skills you want to use. Install the latest version of [Codex](https://developers.openai.com/codex/cli) or the [ChatGPT desktop app](https://developers.openai.com/codex/app).

If your admin has already configured your device, follow your organization's launch instructions.

## Codex in the terminal

### Use the Unity Gateway CLI (recommended)

[Install `ug`](<../coding_agent_quickstart.md>), then run this command from your project directory:

```bash
ug codex
```

Follow the prompts to select your workspace and sign in. `ug` configures the connection and opens Codex in your terminal. Start working with the same prompts and commands you already use. To change models, enter `/model`.

Continue to [Add MCP tools](#add-mcp-tools) or [Add skills](#add-skills) to give Codex access to data and shared instructions.

## ChatGPT desktop

### Use the Unity Gateway CLI (recommended)

On macOS and Linux, [install `ug`](<../coding_agent_quickstart.md>) and run this command in an interactive terminal:

```bash
ug configure --agents codex
```

Select your workspace and sign in. If prompted, approve the system configuration update with your device password. `ug` configures the Unity Gateway connection and OAuth token refresh.

Open or restart the desktop app and start a Codex conversation. Use the model picker to change models. The `ug codex` command opens the terminal agent; open the desktop app normally after configuration.

On Windows, use the manual model configuration below. You can still use `ug mcp add` and `ug skills add` to add tools and skills, then restart the app.
