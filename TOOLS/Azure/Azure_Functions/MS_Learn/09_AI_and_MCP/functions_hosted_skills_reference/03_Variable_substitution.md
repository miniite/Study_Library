---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP/functions_hosted_skills_reference/03_Variable_substitution"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-reference"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions hosted skills reference - Variable substitution

[← App-wide configuration (agents.config.yaml)](<02_App_wide_configuration_agents_conf.md>) · [MCP server configuration (mcp.json) →](<04_MCP_server_configuration_mcp_json.md>) · section 3/11 of [Azure Functions hosted skills reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/11)** - Reference for agent file fields, app configuration, MCP servers, skills, tools, model providers, managed identity, and built-in endpoints in Azure Functions hosted skills.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-reference](https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The runtime can substitute app settings and environment variables into string values in agent front matter, agent instruction bodies, `agents.config.yaml`, and `mcp.json`. 

For substitutions, use either `$SETTING_NAME` or `%SETTING_NAME%`. The runtime handles these two formats the same way. Variable names must start with a letter or underscore and can contain letters, numbers, and underscores.

```yaml
model: $FOUNDRY_MODEL
system_tools:
  dynamic_sessions_code_interpreter:
    endpoint: %ACA_SESSION_POOL_ENDPOINT%
```

```markdown
Email the summary to $TO_EMAIL.
```

```json
{
  "servers": {
    "office365": {
      "type": "http",
      "url": "$O365_MCP_SERVER_URL"
    }
  }
}
```

Substitution rules:

+ Applies to string values, including strings nested in objects or lists. Doesn't apply to object keys.
+ Fenced code blocks in agent instruction bodies aren't substituted, so examples can include literal `$VALUE` or `%VALUE%` text.
+ Use `$$SETTING_NAME` or `%%SETTING_NAME%%` for literal placeholders in substituted content.
+ Missing variables are left unchanged. Empty values resolve to empty strings.
+ Substitution is a single pass. The `${SETTING_NAME}` syntax isn't supported.
+ To disable substitution for one agent, set `substitute_variables: false` in the agent file. This setting doesn't disable substitution in `agents.config.yaml` or `mcp.json`.
