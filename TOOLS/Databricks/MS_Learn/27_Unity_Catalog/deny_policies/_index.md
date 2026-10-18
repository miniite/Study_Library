---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/deny_policies"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/deny-policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# ABAC DENY policies (Beta)

**Learn page, split into 8 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/deny-policies)

<!-- explainer:start -->
> **From Microsoft Learn** - Azure Databricks Unity Catalog ABAC DENY policies (Beta) explicitly deny the MANAGE ACCESS CONTROL privilege on securable objects based on governed tags, always taking precedence over grants.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/deny-policies](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/deny-policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

ABAC DENY policies are in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). DENY policies are attached at the metastore, catalog, or schema level and deny the [`MANAGE ACCESS CONTROL`](<../privileges_reference/_index.md>) privilege on the supported securable types. See [Supported securable types and privileges](#supported-types). To attach a DENY policy across every catalog in the metastore, see [Metastore-level ABAC policies (Beta)](<../metastore_policies/_index.md>).

ABAC DENY policies explicitly deny Unity Catalog privileges to principals on securable objects whose governed tags match a condition, always taking precedence over any grant. This page covers how to create, edit, list, and delete ABAC DENY policies, what it means to deny `MANAGE ACCESS CONTROL`, and the current scope and limitations.

You can create and manage ABAC DENY policies using Catalog Explorer, SQL, the [REST API](https://docs.databricks.com/api/uc-abac-policies/v1/policy), [Terraform](https://registry.terraform.io/providers/databricks/databricks/latest/docs/data-sources/policy_info), or the [Databricks SDKs](https://databricks-sdk-py.readthedocs.io/en/stable/workspace/catalog/policies.html).

For an overview of ABAC and core concepts, including governed tags and built-in functions such as `has_tag` and `has_tag_value`, see [Core concepts for attribute-based access control (ABAC)](<../core_concepts/_index.md>).

## Sections (read in order)

1. [Compute requirements + What is a DENY policy](<01_Compute_requirements_What_is_a_DEN.md>)
2. [What does it mean to deny MANAGE ACCESS CONTROL?](<02_What_does_it_mean_to_deny_MANAGE_A.md>)
3. [Supported securable types and privileges](<03_Supported_securable_types_and_priv.md>)
4. [Create a DENY policy](<04_Create_a_DENY_policy.md>)
5. [Edit a DENY policy](<05_Edit_a_DENY_policy.md>)
6. [Show policies](<06_Show_policies.md>)
7. [Considerations for data sharing](<07_Considerations_for_data_sharing.md>)
8. [Limitations](<08_Limitations.md>)
