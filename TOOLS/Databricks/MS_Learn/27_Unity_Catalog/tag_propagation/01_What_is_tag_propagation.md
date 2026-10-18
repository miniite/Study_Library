---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/tag_propagation/01_What_is_tag_propagation"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/tag-propagation"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tag propagation - What is tag propagation?

[← overview](<_index.md>) · [How tag propagation works →](<02_How_tag_propagation_works.md>) · section 1/5 of [Tag propagation](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how tag propagation automatically applies governed tags to derived tables and views based on lineage, keeping classification and ABAC consistent.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/tag-propagation](https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/tag-propagation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Tag propagation copies a governed tag from a source table or column to the new tables and views you build from it. When you run a [supported operation](#supported-operations), such as `CREATE TABLE AS SELECT`, Azure Databricks identifies the source objects from [lineage](<../data_lineage/_index.md>) and applies their governed tags to the object the operation creates or updates.

For example, if a source column carries the `pii` tag with the value `ssn` and you build a table from it with `CREATE TABLE AS SELECT`, propagation applies the same `pii` tag to the corresponding column in the new table.

Propagation keeps governed tags consistent as data moves downstream, so you don't have to tag each new table and view by hand. This matters most for [attribute-based access control (ABAC)](<../abac.md>): when a tag propagates to a derived column, an existing ABAC policy that matches that tag, such as a column mask, applies to the derived data without anyone tagging it first.

Propagation applies only to governed tags, including system tags, and you enable it for each governed tag individually.

## Why use tag propagation?

When you build a new table or view from a tagged source, the source's governed tags do not carry over on their own. Without propagation, you tag each derived object again by hand, tags drift out of sync, and an ABAC policy that masks a column on the source might not apply to the same data downstream.

Tag propagation moves governed tags with the data, so you can:

- **Tag the source one time.** Azure Databricks applies the source's governed tags to the tables and to the views derived from them.
- **Enforce ABAC policies on derived data automatically.** When a governed tag propagates to a derived column, an existing ABAC policy that matches that tag applies immediately, without tagging the derived column first.
