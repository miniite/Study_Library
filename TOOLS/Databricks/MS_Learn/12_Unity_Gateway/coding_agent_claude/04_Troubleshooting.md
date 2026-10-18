---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/coding_agent_claude/04_Troubleshooting"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-claude"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect Claude Code - Troubleshooting

[← Claude connectors](<03_Claude_connectors.md>) · [overview ↑](<_index.md>) · section 4/4 of [Connect Claude Code](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Connect Claude Code (CLI) and the Claude desktop app to Unity Gateway to route requests through governed Azure Databricks models and external providers.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-claude](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/coding-agent-claude); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Claude Code does not connect:** Run `ug doctor` if you use `ug`. For manual setup, check your workspace hostname, token, model name, and model permissions.
- **Desktop sign-in fails:** Check the client ID, `/oidc` issuer, and `ai-gateway` scope. The registered redirect URL must match the connector's host and port: `53180` for models and MCPs, or `53280` for skills in this guide. OAuth application changes can take [up to 30 minutes](<../../24_Technology_partners/enable_disable_oauth.md>) to take effect.
- **A desktop model is missing:** Check your model permissions. Under **Connection > Models > Model list**, add the model's full Unity Catalog name. An explicit list replaces automatic discovery, so include all models you want to use. Apply the changes and restart.
- **An MCP or skill connector fails:** Check its URL and permissions. The **Authorization server** field must contain the JSON array shown above. Click **Sign in & test** to inspect the error.
- **Workspace sign-in works, but a tool asks you to log in:** Open the login link returned by the MCP, sign in to the external provider, then retry the call. Workspace and provider sign-in are separate steps.
- **Claude Code OAuth reports a redirect mismatch or the connection times out:** For a custom OAuth app, match its redirect URL to the callback host and port, and check [network access](<../authentication_networking.md#networking>). OAuth app changes can take [up to 30 minutes](<../../24_Technology_partners/enable_disable_oauth.md>) to take effect.

## Next steps

- [ug CLI reference](<../coding_agent_ug_cli.md>)
- [Add tools and skills](<../coding_agent_mcp_skills/_index.md>)
