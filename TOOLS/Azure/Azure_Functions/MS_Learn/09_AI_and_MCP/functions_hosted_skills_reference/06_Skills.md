---
id: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP/functions_hosted_skills_reference/06_Skills"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Functions/MS_Learn/09_AI_and_MCP"
tools: ["Azure_Functions"]
source: "https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-reference"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Functions hosted skills reference - Skills

[← Azure connectors](<05_Azure_connectors.md>) · [Sandboxed execution →](<07_Sandboxed_execution.md>) · section 6/11 of [Azure Functions hosted skills reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/11)** - Reference for agent file fields, app configuration, MCP servers, skills, tools, model providers, managed identity, and built-in endpoints in Azure Functions hosted skills.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-reference](https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Store reusable prompt assets under `skills/`. They help keep the base agent instructions small while making domain-specific instructions available when needed. The runtime uses the [Agent Skills](https://agentskills.io/) format.

### Skill format

The runtime scans `skills/` in the function app project root and recursively discovers folders that contain `SKILL.md`.

```text
skills/
  incident-response/
    SKILL.md
    triage-checklist.md
    escalation-policy.md
```

The `SKILL.md` file contains YAML front matter followed by markdown instructions.

```markdown
---
name: incident-response
description: Triage production incidents, summarize impact, and recommend next steps. Use when the task mentions incidents, outages, alerts, or severity levels.
---

Follow the incident response checklist in [triage-checklist.md](triage-checklist.md).
```

### Authoring rules

Follow these guidelines when creating your agent files and other project resources:

+ Every skill folder must contain a `SKILL.md` file.
+ The `name` and `description` fields are required.
+ Use lowercase letters, numbers, and single hyphens for skill names. Don't use spaces, underscores, uppercase letters, leading hyphens, trailing hyphens, or repeated hyphens.
+ Skill names must be unique across the app.
+ The description should explain both what the skill does and when the agent should use it. The runtime loads skill names and descriptions first so the agent can decide when to load the full skill.
+ Skills can include multiple markdown files in the same skill folder. Reference supporting markdown files from `SKILL.md` by using relative links.
+ The Azure Functions hosted skills support only markdown files as skill content. If a skill needs executable behavior, package that code as a [custom Python tool](#custom-python-tools) and refer to the tool by name from the skill instructions.

### Filtering skills per agent

Agents inherit all discovered skills by default. Disable or exclude skills in an agent file when a specific agent shouldn't use them:

```yaml
skills: false
```

```yaml
skills:
  exclude:
    - incident-response
```
