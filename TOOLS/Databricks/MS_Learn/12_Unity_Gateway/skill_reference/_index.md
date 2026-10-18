---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/skill_reference"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/skill-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Skills API and SDK reference

**Learn page, split into 7 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/skill-reference)

<!-- explainer:start -->
> **From Microsoft Learn** - Create, upload, finalize, discover, share, update, and delete Unity Catalog skills with the REST API, the Databricks CLI, and the Databricks SDKs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/skill-reference](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/skill-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). Account admins can manage access to this feature from the account console **Previews** page. See  [Manage account-level previews](<../../25_Administration/manage_previews.md#account>).

Use these examples to automate skill management. The API represents each skill as a `Skill` resource named `skills/{catalog}.{schema}.{skill}`. To author and publish a skill with an agent, see [Create and share skills](<../create_share_uc_skills.md>). For privileges and governance, see [Govern skills](<../govern_skills.md>). Skills don't have Terraform or Declarative Automation Bundles resources.

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [API operations](<02_API_operations.md>)
3. [Create a skill](<03_Create_a_skill.md>)
4. [Find a skill](<04_Find_a_skill.md>)
5. [Grant access](<05_Grant_access.md>)
6. [Update a skill](<06_Update_a_skill.md>)
7. [Delete a skill](<07_Delete_a_skill.md>)
