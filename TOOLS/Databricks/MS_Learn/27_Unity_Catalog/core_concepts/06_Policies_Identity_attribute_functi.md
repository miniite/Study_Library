---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/core_concepts/06_Policies_Identity_attribute_functi"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/core-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Core concepts for attribute-based access control (ABAC) - Policies - Identity attribute functions (Beta)

[← Policies - Conditions and built-in functions](<05_Policies_Conditions_and_built_in_f.md>) · [Policies - Context attribute functions (Beta) →](<07_Policies_Context_attribute_functio.md>) · section 6/11 of [Core concepts for attribute-based access control (ABAC)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/11)** - Learn ABAC core concepts: governed tags, policies, UDFs, policy scope, tag inheritance, separation of duties, and benefits in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/core-concepts](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/core-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Identity attributes in ABAC policies are in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To use them, an account admin must:

- Enable the **Identity Attributes in ABAC Policies** preview from the account console **Previews** page. See  [Manage account-level previews](<../../25_Administration/manage_previews.md#account>).
- Configure identity attribute provisioning for the account. See [Identity attributes](<../../25_Administration/identity_attributes.md>).

Identity attribute functions evaluate properties of the user running the query, such as department, country, or job role. These attributes can be provisioned from your identity provider and referenced directly in policy conditions. This lets you express more flexible conditions without creating separate groups for every combination of identity properties. When identity information changes in your identity provider, policies use the updated attribute values, just as they use updated group membership.

Warning

Do not use identity attributes to store sensitive information.

| Function | Context | Description |
| --- | --- | --- |
| `has_identity_attribute_value('attribute_key', 'value')` | Column mask (`WHEN`) | Returns `true` when `value` is one of the values of the querying user’s identity attribute `attribute_key`. |
| `has_identity_attribute_tag_match('attribute_key', 'tag_key')` | Column mask (`WHEN`) | Returns `true` when any value of the querying user’s identity attribute `attribute_key` matches the value of the governed tag `tag_key` on the resource. Returns `false` if the tag has no value. |

These functions are supported in the `WHEN` clause of column mask policies.

Keep the following behavior in mind when you write policies that use them:

- **A missing attribute resolves to `false`.** If the user has no value for the attribute, has no attributes at all, or the attribute does not exist, the function returns `false` rather than raising an error. Phrase conditions so that this `false` result restricts access. See [Identity attribute conditions](<../policy_evaluation/_index.md>).
- **Attribute keys and values are case-sensitive** and compared exactly: `Finance` and `finance` do not match.
- **Attribute changes are not instant.** Changes in your identity provider are not synced to Azure Databricks immediately. See [identity attributes](<../../25_Administration/identity_attributes.md>) for more information.

For the attributes Azure Databricks supports and how they are provisioned, see [identity attributes](<../../25_Administration/identity_attributes.md>). For examples of how to use identity attributes in policies, see [Mask a column based on attributes of the querying user](<../common_patterns/_index.md>).
