---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/governed_tags/01_What_are_governed_tags"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Governed tags - What are governed tags?

[← overview](<_index.md>) · [Why use governed tags? →](<02_Why_use_governed_tags.md>) · section 1/4 of [Governed tags](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to create governed tags, which automatically enforce policies that restrict the ability to create, manage, and use tags.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/](https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Governed tags are account-level tags with built-in rules for consistency and control. When you create a governed tag, you also define a tag policy. That policy enforces how the tag can be used. Governed tags can be applied to Unity Catalog objects such as tables and catalogs and workspace objects such as Databricks apps, dashboards, Genie Agents, and notebooks. Governed tags cannot be applied to compute resources, like SQL warehouses, or jobs, which use a separate tagging mechanism. Governed tags ensure that tags are consistently applied and conform to organizational standards. They help prevent inconsistent naming, unauthorized tag assignments, or incorrect tag values.

Governed tags allow administrators to:

- Mark specific tag keys as governed.
- Define the set of allowed values for each governed tag.
- Control which users and groups can assign governed tags and manage their definitions.

When a tag is governed, it can still be applied to any applicable object. However, the policy ensures that only users with the appropriate permissions can assign values to that tag, and only from a predefined set of allowed values. This governance helps maintain consistency, security, and compliance across metadata tagging in your account.

Account and metastore admins can see how many governed tags are in use on the [Data page](<../../25_Administration/data.md>) in Governance Hub.

You can create a maximum of 1,000 governed tags per account.
