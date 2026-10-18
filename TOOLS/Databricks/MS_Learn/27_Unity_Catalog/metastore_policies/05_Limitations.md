---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/metastore_policies/05_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/metastore-policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Metastore-level ABAC policies (Beta) - Limitations

[← Policy quotas](<04_Policy_quotas.md>) · [overview ↑](<_index.md>) · section 5/5 of [Metastore-level ABAC policies (Beta)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Attach ABAC policies at the metastore level in Unity Catalog (Beta) so a single row filter, column mask, GRANT, or DENY policy applies across every catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/metastore-policies](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/metastore-policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **SQL targets the current metastore only.** `ON METASTORE` always targets the metastore you are operating in. Specifying a metastore name after `ON METASTORE` returns a syntax error, and you can't manage policies on a different metastore.
- **GRANT and DENY targets.** GRANT and DENY policies can't target non-catalog objects in the metastore, such as external locations, storage credentials, shares, recipients, providers, and connections. For the full object hierarchy, see [The Unity Catalog object hierarchy](<../securable_objects/_index.md>).
- **Information schema.** The [`ABAC_POLICY_DEFINITIONS`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/information-schema/abac_policy_definitions) view doesn't have a `metastore_name` column. A metastore-level policy is identified by `on_securable_type` = `METASTORE`.

- **Disaster recovery.** [Unity Catalog-managed disaster recovery](<../../25_Administration/managed_disaster_recovery/_index.md>) does not replicate metastore-level policies when replicating your Azure Databricks deployment to a secondary region. In the case of an outage, objects previously protected by a metastore-level ABAC policy are replicated without protection.

## More information

- [Core concepts for attribute-based access control (ABAC)](<../core_concepts/_index.md>)
- [Create and manage row filter and column mask policies](<../policies/_index.md>)
- [ABAC GRANT policies](<../grant_policies/_index.md>)
- [ABAC DENY policies (Beta)](<../deny_policies/_index.md>)
- [Best practices for ABAC policies](<../best_practices.md>)
