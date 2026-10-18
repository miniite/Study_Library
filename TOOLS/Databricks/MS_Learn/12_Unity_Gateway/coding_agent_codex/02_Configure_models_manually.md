---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/coding_agent_codex/02_Configure_models_manually"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-codex"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect Codex - Configure models manually

[← Prerequisites](<01_Prerequisites.md>) · [Add MCP tools →](<03_Add_MCP_tools.md>) · section 2/5 of [Connect Codex](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Connect the Codex CLI and the ChatGPT desktop app to Unity Gateway to route requests through governed Azure Databricks models, MCP tools, and skills.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-codex](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-codex); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These settings apply to both the terminal agent and desktop app. Close Codex, then open or create `~/.codex/config.toml`. On Windows, use `%USERPROFILE%\.codex\config.toml`.

Merge the following settings into the file. Keep `model` and `model_provider` at the top level, before any table headers, and preserve unrelated settings.

```toml
model = "<catalog>.<schema>.<model-name>"
model_provider = "databricks"

[model_providers.databricks]
name = "Databricks"
base_url = "https://<workspace-hostname>/ai-gateway/codex/v1"
wire_api = "responses"
requires_openai_auth = false
supports_websockets = false
http_headers = { Authorization = "Bearer <databricks-pat>" }
```

Replace the model placeholder with its full Unity Catalog name, `<workspace-hostname>` with your workspace hostname, and `<databricks-pat>` with your personal access token. This example stores the token locally; keep the file private and use your own token.

Run `codex` from your project directory or reopen the desktop app. If your device has managed provider settings, ask your admin to update them; those settings take precedence over this user configuration.

See [OpenAI's configuration reference](https://developers.openai.com/codex/config-reference) for field details.
