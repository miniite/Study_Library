---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/govern_skills"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/govern-skills"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Govern skills

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/govern-skills)

<!-- explainer:start -->
> **From Microsoft Learn** - Govern skills in Unity Catalog: enable the feature, set up a governed schema, grant create, write, and read privileges, and audit skill activity.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/govern-skills](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/govern-skills); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). Account admins can manage access to this feature from the account console **Previews** page. See  [Manage account-level previews](<../25_Administration/manage_previews.md#account>).

A skill is a first-class Unity Catalog securable in the three-level namespace (`catalog.schema.skill`). You control who can create, update, read, and share skills through the same catalogs, schemas, and grants that protect the rest of your data.

If you author or use skills rather than administer them, see [Create and share skills](<create_share_uc_skills.md>) and [Discover and use skills](<use_uc_skills.md>).

## Set up a governed schema for skills

Skills live in a Unity Catalog schema, so decide which catalog and schema will hold them before you grant access. A common pattern is a dedicated catalog (for example, `skills`) with one schema per domain or team (`sql_skills`, `etl_skills`), which keeps grants and discovery simple.

The schema must be backed by a standard Unity Catalog catalog (not a foreign or federated one) and must resolve to a managed storage location, otherwise skill creation fails. Skill contents are stored in Unity Catalog-managed storage, using the schema's managed location, or the catalog's, or the metastore storage root, in that order. See [Specify a managed storage location in Unity Catalog](<../06_Data_guides/managed_storage.md>).

## Grant access to skills

Skills use the standard Unity Catalog privilege model. Because skills keep their contents in Unity Catalog-managed object storage, much like volumes, you govern them with the volume privileges `CREATE VOLUME`, `WRITE VOLUME`, and `READ VOLUME`. To reach any skill, a principal first needs traversal privileges on the containing catalog and schema.

| Privilege | Grant it to | What it allows |
| --- | --- | --- |
| `USE CATALOG` | Everyone who works with skills | Traverse the catalog that contains the skill schema. |
| `USE SCHEMA` | Everyone who works with skills | Traverse the schema that contains the skills. |
| `CREATE VOLUME` | Skill authors | Create new skills in the schema. |
| `WRITE VOLUME` (with `READ VOLUME`) | Skill authors | Upload and update the contents of a skill. `WRITE VOLUME` alone isn't sufficient: grant `READ VOLUME` alongside it so authors can update skills. |
| `READ VOLUME` | Skill consumers | Read a skill's metadata and download its contents. This is the privilege you grant to share a skill. |

Grant these privileges from **Catalog Explorer** on the catalog and schema, the same way you grant access to other securables. See [Manage privileges in Unity Catalog](<../27_Unity_Catalog/manage_privileges/_index.md>). To grant access with the API, the Databricks CLI, or an SDK, see [Grant access](<skill_reference/05_Grant_access.md#grant-access>) in the Skills API and SDK reference.

The user who creates a skill is its owner. Only the owner, or a principal with `MANAGE` on the skill, can change its grants, so sharing a skill on behalf of others requires ownership or `MANAGE`.

Note

Sharing a skill is a Unity Catalog grant, not a copy. When you grant `READ VOLUME`, the consumer's agent reads the live skill under your grants and audit. There's no separate share step and nothing is duplicated. For how consumers then load a shared skill or a whole schema, see [Discover and use skills](<use_uc_skills.md#use-a-schemas-skills-live>).

## Use ABAC GRANT policies

Instead of granting `APPLY_TAG`, `READ_METADATA`, `READ_VOLUME`, and `WRITE_VOLUME` on each skill, use an ABAC [GRANT policy](<../27_Unity_Catalog/grant_policies/_index.md>) to grant these privileges dynamically to every skill in a catalog or schema whose governed tags match a condition. GRANT policies for skills are in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). For details about creating and managing GRANT policies, see [ABAC GRANT policies](<../27_Unity_Catalog/grant_policies/_index.md>).

## Account and compliance considerations

- **Workspace-to-metastore assignment**: skills are only reachable from workspaces assigned to the metastore that holds them, following the same assignment rules as your other Unity Catalog data.
- **Compliance Security Profile**: in workspaces that enforce the [Compliance Security Profile](<../26_Security_compliance/security_profile.md>) (for example, HIPAA), creating, updating, and deleting skills is blocked. Reading skills that already exist is still allowed.

## Audit skill activity

Unity Catalog records control-plane operations on skills, including create, update, delete, read, and permission changes. Use this audit trail to review who created or modified a skill and who was granted access. To query Unity Catalog audit logs, see [Audit log system table reference](<../25_Administration/audit_logs.md>).

## Next steps

- [Create and share skills](<create_share_uc_skills.md>) to develop a skill locally and publish it to a governed schema.
- [Discover and use skills](<use_uc_skills.md>) to find and load skills your teams have shared.
- [Skills API and SDK reference](<skill_reference/_index.md>) to automate skill management with the REST API, the Databricks CLI, and the SDKs.
- [AI governance with Unity Gateway](<../28_AI_governance/ai_gateway.md>) to govern AI traffic, MCP servers, and skills from a central location.
