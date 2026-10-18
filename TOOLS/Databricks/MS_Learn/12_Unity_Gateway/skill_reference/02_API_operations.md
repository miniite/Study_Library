---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/skill_reference/02_API_operations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/skill-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Skills API and SDK reference - API operations

[← Prerequisites](<01_Prerequisites.md>) · [Create a skill →](<03_Create_a_skill.md>) · section 2/7 of [Skills API and SDK reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Create, upload, finalize, discover, share, update, and delete Unity Catalog skills with the REST API, the Databricks CLI, and the Databricks SDKs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/skill-reference](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/skill-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The [Skills REST API](https://docs.databricks.com/api/ai-gateway/v1/skill) provides these operations. Each also requires `USE CATALOG` and `USE SCHEMA` on the parent. Follow each link for its fields, permissions, and responses.

| Operation | Use case | Required permissions |
| --- | --- | --- |
| [Create](https://docs.databricks.com/api/ai-gateway/v1/create-skill) | Create a skill and provision its bundle storage. | `CREATE VOLUME` on the schema |
| [Upload](https://docs.databricks.com/api/workspace/files/upload) | Upload `SKILL.md` and any supporting files through the Files API. | `WRITE VOLUME` and `READ VOLUME` on the skill |
| [Finalize](https://docs.databricks.com/api/ai-gateway/v1/finalize-skill) | Read and validate `SKILL.md`, then set the skill's bundle name and description. | `READ VOLUME` on the skill |
| [List](https://docs.databricks.com/api/ai-gateway/v1/list-skills) | Find skills you can access in a schema. | `READ VOLUME`, `READ METADATA`, or `MANAGE` on the skill |
| [Get](https://docs.databricks.com/api/ai-gateway/v1/get-skill) | Read a skill's metadata and current `etag`. | `READ VOLUME`, `READ METADATA`, or `MANAGE` on the skill |
| [Update](https://docs.databricks.com/api/ai-gateway/v1/update-skill) | Change the skill's comment. | `MANAGE` on the skill |
| [Delete](https://docs.databricks.com/api/ai-gateway/v1/delete-skill) | Remove a skill and its bundle. | `MANAGE` on the skill |

The skill's owner holds all of these on the skill. See [Grant access to skills](<../govern_skills.md#grant-access>).
