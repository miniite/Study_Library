---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/uc_skills"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/agents/uc-skills/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Skills support in Unity Gateway

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/agents/uc-skills/)

<!-- explainer:start -->
> **From Microsoft Learn** - Unity Gateway Skills are governed SKILL.md instruction files you publish, share, and secure with Unity Catalog; agents download them or load them live over MCP.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/agents/uc-skills/](https://learn.microsoft.com/en-us/azure/databricks/agents/uc-skills/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). Account admins can manage access to this feature from the account console **Previews** page. See  [Manage account-level previews](<../25_Administration/manage_previews.md#account>).

Unity Gateway Skills give you a central location to discover, publish, and govern agent skills across your organization. There are no copies to keep in sync, and anyone with access can discover what already exists instead of asking around.

On Azure Databricks, a skill is a first-class Unity Catalog securable (`catalog.schema.skill`), so you share it with people or groups using the same permissions, tags, and audit that protect your tables.

Unity Gateway Skills follow the [SKILL.md specification format](https://agentskills.io/home). Skills teach an agent how to do one task well, such as analyzing a table, following a runbook, or applying your team's SQL conventions.

![UG Skills and your agent](<../_media/what_is_uc_skills_diagram_4d96a4_8db0ab.png>)

| Task | Description |
| --- | --- |
| [Discover and use Unity Gateway Skills](<use_uc_skills.md>) | Connect your coding agent to Azure Databricks, then discover and use governed skills your team published. |
| [Create and share Unity Gateway Skills](<create_share_uc_skills.md>) | Develop a skill locally, publish it to Unity Catalog, and share it so any teammate's agent can use it. |
| [Govern skills](<govern_skills.md>) | Enable skills, set up a governed schema, and grant the privileges that control who can create, read, and share them. |
