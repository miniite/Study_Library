---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/tag_propagation/02_How_tag_propagation_works"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/tag-propagation"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tag propagation - How tag propagation works

[← What is tag propagation?](<01_What_is_tag_propagation.md>) · [Permissions →](<03_Permissions.md>) · section 2/5 of [Tag propagation](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how tag propagation automatically applies governed tags to derived tables and views based on lineage, keeping classification and ABAC consistent.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/tag-propagation](https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/tag-propagation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After you enable propagation for a governed tag, Azure Databricks propagates that tag whenever it detects a [supported operation](#supported-operations) that derives or updates a target object from one or more sources. Propagation is:

- **Per tag.** Propagation is off by default and enabled individually for each governed tag. See [Enable tag propagation](#enable).
- **Lineage-based.** Tags follow the [lineage](<../data_lineage/_index.md>) recorded for a supported operation, at both the table and column level.
- **A system operation.** After a tag is enabled for propagation, Azure Databricks propagates it automatically. It does not depend on any permission the user who runs the operation has on the derived object or the governed tag.
- **Asynchronous.** Propagation runs in the background and does not block query execution. It happens shortly after the operation completes, so propagated tags usually appear on the derived object within minutes.

### Supported operations

Tag propagation applies when you run one of the following operations on [serverless compute](<../../18_Compute/serverless.md>):

- `CREATE TABLE AS SELECT` (CTAS)
- `CLONE` (table-level tags only)
- `CREATE VIEW`, `ALTER VIEW`, and `CREATE OR REPLACE VIEW`
- `INSERT INTO ... SELECT`
- `MERGE`

Governed tags propagate at both the table and column level:

- Table-level tags on a source table propagate to the derived table or view. If a source table carries several governed tags, the derived object receives all of them.
- Column-level tags propagate to the corresponding derived column. For example, a source column tagged `pii` with the value `ssn` propagates the same tag to the matching column in the new table.

### Conflict resolution

A conflict occurs when a target would receive the same governed tag key with more than one value. This happens when multiple sources carry the same tag key with different values, or when the target already has that tag key assigned with a different value.

For example, if two source tables carry `sensitivity_level` with different values, Azure Databricks treats the propagation to a derived table as a conflict.

When a conflict occurs, Azure Databricks applies the tag's **default propagation value**. A user with `MANAGE` on the governed tag sets this value when they enable propagation, which lets your organization define deterministic behavior, such as always applying the most restrictive sensitivity level. See [Enable tag propagation](#enable).

### Propagation visibility

Propagated tags appear alongside directly assigned tags on Unity Catalog objects in Catalog Explorer. For each tag assignment, you can see how the tag was applied, so you can tell a propagated tag apart from one that was:

- Directly assigned
- Inherited
- Applied by automation, such as [Data Classification](<../data_classification/_index.md>)
