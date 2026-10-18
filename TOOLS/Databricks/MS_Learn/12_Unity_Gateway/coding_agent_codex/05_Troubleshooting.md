---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/coding_agent_codex/05_Troubleshooting"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-codex"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect Codex - Troubleshooting

[← Add skills](<04_Add_skills.md>) · [overview ↑](<_index.md>) · section 5/5 of [Connect Codex](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Connect the Codex CLI and the ChatGPT desktop app to Unity Gateway to route requests through governed Azure Databricks models, MCP tools, and skills.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-codex](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-codex); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **The desktop app still asks for OpenAI sign-in:** On macOS or Linux, rerun `ug configure --agents codex` interactively and complete the system configuration update. The CLI profile alone does not configure the desktop app. For manual setup, check that `model_provider` is at the top level and `requires_openai_auth = false` is in the provider table. Do not add that flag to a provider that uses an `auth` table for OAuth token refresh.
- **Requests fail with a WebSocket error:** Set `supports_websockets = false` in the active Azure Databricks provider table. If your admin manages that configuration, ask them to update it. Restart the app afterward.
- **A model is missing:** Check your model permissions. Set `model` to its full Unity Catalog name in the active configuration and start a new conversation.
- **An MCP or skill connection fails:** Check the URL, permissions, and connector error. For manual connections, also check token expiration. For `ug` setup problems, run `ug doctor`. A downloaded skill can remain available even if the registry connection fails.
- **Workspace sign-in works, but a tool asks you to log in:** Open the login link returned by the MCP, sign in to the external provider, then retry the call. Workspace and provider sign-in are separate steps.
- **OAuth reports a redirect mismatch or the connection times out:** Match the OAuth app's redirect URL to the exact URL Codex reports, including any suffix, and check [network access](<../authentication_networking.md#networking>). OAuth app changes can take [up to 30 minutes](<../../24_Technology_partners/enable_disable_oauth.md>) to take effect.

## Next steps

- [ug CLI reference](<../coding_agent_ug_cli.md>)
- [Add tools and skills](<../coding_agent_mcp_skills/_index.md>)
