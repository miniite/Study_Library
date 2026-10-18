---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/governed_tags/02_Why_use_governed_tags"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Governed tags - Why use governed tags?

[← What are governed tags?](<01_What_are_governed_tags.md>) · [How governed tags work →](<03_How_governed_tags_work.md>) · section 2/4 of [Governed tags](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to create governed tags, which automatically enforce policies that restrict the ability to create, manage, and use tags.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/](https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Governed tags enable a wide range of governance and operational use cases, including:

- **Data classification:** Enforce the use of standardized tags for sensitive data, regulatory compliance, or business domains.
- **Attribute-based access control (ABAC)**: Use governed tags as attributes in access policies to enforce fine-grained, dynamic permissions based on data classification. See [Attribute-based access control in Unity Catalog](<../abac.md>).
- **Cost management:** Require cost center or project tags on resources to enable accurate chargeback and reporting.
- **Resource discovery:** Improve searchability and organization by ensuring consistent tagging across catalogs, schemas, tables, and other assets.
- **Certify trusted data:** Mark assets that meet your readiness criteria as certified, so data consumers know they can rely on them. See [Flag data as certified or deprecated](<../certify_deprecate_data.md>).
- **Deprecate stale data:** Flag assets that are outdated or no longer maintained as deprecated, so consumers avoid building on stale data. See [Flag data as certified or deprecated](<../certify_deprecate_data.md>).
