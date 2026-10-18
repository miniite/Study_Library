---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/grant_policies/02_Supported_securable_types_and_priv"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/grant-policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# ABAC GRANT policies - Supported securable types and privileges

[← Compute requirements + What is a GRANT policy](<01_Compute_requirements_What_is_a_GRA.md>) · [How GRANT policies interact with direct grants →](<03_How_GRANT_policies_interact_with_d.md>) · section 2/9 of [ABAC GRANT policies](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/9)** - Azure Databricks Unity Catalog ABAC GRANT policies dynamically grant privileges on supported securable types based on governed tags.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/grant-policies](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/grant-policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

GRANT-policy support for agent services and skills is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To use GRANT policies with either securable type, an account admin must enable **Enhanced Unity AI Gateway** from the account console **Previews** page. See [Manage Databricks previews](<../../25_Administration/manage_previews.md>). The other securable types in this table are generally available.

The following table shows the supported types and their policy-grantable privileges. Unity Catalog validates the privileges you name against the securable type when you create the policy, and rejects any privilege the type doesn't support. The Availability column shows the release status of GRANT-policy support for each securable type.

| Securable type | Availability | `APPLY_TAG` | `EXECUTE` | `READ_METADATA` | `READ_VOLUME` | `WRITE_VOLUME` |
| --- | --- | --- | --- | --- | --- | --- |
| Model | GA | ✓ | ✓ | ✓ | — | — |
| Model service | GA | ✓ | ✓ | ✓ | — | — |
| Model provider service | GA | ✓ | ✓ | ✓ | — | — |
| MCP service | GA | ✓ | ✓ | ✓ | — | — |
| Agent service | Beta | ✓ | ✓ | ✓ | — | — |
| Skill | Beta | ✓ | — | ✓ | ✓ | ✓ |

In SQL, use the plural securable type after `FOR`, such as `GRANT EXECUTE FOR MODEL SERVICES` or `GRANT READ_VOLUME FOR SKILLS`. You can write the type with spaces, as `MODEL SERVICES`, or with underscores, as `MODEL_SERVICES`. Singular forms are not accepted. In the REST API, set `for_securable_type` to the singular form with underscores, for example `MODEL_SERVICE`.

GRANT policies can be attached to a catalog or a schema.

For the full list of privileges you can grant directly on each object type, see [Unity Catalog privileges reference](<../privileges_reference/_index.md>).
