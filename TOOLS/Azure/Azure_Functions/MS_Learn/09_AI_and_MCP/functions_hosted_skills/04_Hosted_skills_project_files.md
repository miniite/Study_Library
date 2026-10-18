---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP/functions_hosted_skills/04_Hosted_skills_project_files"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions hosted skills - Hosted skills project files

[← Works with other Microsoft AI platforms](<03_Works_with_other_Microsoft_AI_plat.md>) · [Create and test with the hosted skills canvas →](<05_Create_and_test_with_the_hosted_sk.md>) · section 4/7 of [Azure Functions hosted skills](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Add AI reasoning to your function apps with Azure Functions hosted skills. Define behavior in Markdown, respond to events, and connect to tools and services.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills](https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The runtime discovers these files and folders, which deploy with the app project:

| File or folder | Purpose |
| --- | --- |
| `*.agent.md` | Defines hosted skills. YAML front matter configures the hosted skill, and the markdown body becomes the instructions. Your project must have at least one `.agent.md` file. |
| `agents.config.yaml` | (Optional) Defines app-wide runtime defaults, such as model, timeout, and sandbox settings. |
| `mcp.json` | Defines the remote HTTP MCP servers that hosted skills can use as tools, including connector tools for actions such as sending email or working with Teams. |
| `tools/` | (Optional) Contains any custom Python tools you create to provide capabilities not already provided by MCP servers, connections, skills, or sandboxed executions. |
| `skills/` | (Optional) Contains reusable `SKILL.md` prompt assets that hosted skills can load as needed. |

Each `.agent.md` file uses YAML front matter followed by markdown instructions. This example defines a timer-triggered hosted skill that runs daily at 3 PM (UTC):

```markdown
---
name: Daily Tech News Email
description: Fetches top tech news and emails a summary daily.

trigger:
  type: timer_trigger
  args:
    schedule: "0 0 15 * * *"
---

You are a news assistant. When triggered, do the following:

1. Gather today's top technology news from reputable sources.
1. Summarize the stories in a concise HTML email body.
1. Email the summary to $TO_EMAIL with the subject "Daily Tech News Summary".
```

The front matter declares how the hosted skill is invoked. The markdown body is the instruction block that the runtime passes to the model during execution. Environment variable substitution lets instructions and configuration values reference app settings such as `$TO_EMAIL`.

Each `.agent.md` file defines one hosted skill. The file name derives the Azure Function name and the route segment for built-in endpoints. The `name` field is a display name for logs, labels, and documentation.

For the full list of `.agent.md` file fields, app configuration options, and variable substitution rules, see [Azure Functions hosted skills reference](<../functions_hosted_skills_reference/_index.md>).
