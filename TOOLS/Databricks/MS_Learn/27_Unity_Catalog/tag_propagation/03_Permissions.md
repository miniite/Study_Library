---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/tag_propagation/03_Permissions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/tag-propagation"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tag propagation - Permissions

[← How tag propagation works](<02_How_tag_propagation_works.md>) · [Enable tag propagation for a governed tag →](<04_Enable_tag_propagation_for_a_gover.md>) · section 3/5 of [Tag propagation](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how tag propagation automatically applies governed tags to derived tables and views based on lineage, keeping classification and ABAC consistent.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/tag-propagation](https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/tag-propagation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Tag propagation uses the existing [governed tag permissions](<../manage_permissions.md>) model and introduces no new permissions.

| Permission | Role in propagation |
| --- | --- |
| `MANAGE` on a governed tag | Enable or disable propagation for the tag and set its default propagation value. `MANAGE` at the account level grants this for every governed tag in the account. |
| `ASSIGN` on a governed tag | Not required. Propagation is a system operation and does not depend on the user who runs the operation having `ASSIGN`. |

Account admins have `MANAGE` and `ASSIGN` on all governed tags by default. See [Manage permissions on governed tags](<../manage_permissions.md>).

Viewing propagated tags requires no propagation-specific permission. Propagated tags are part of an object's metadata, so any privilege that lets you view the object's tags, such as `BROWSE`, `SELECT`, or `READ METADATA`, also shows its propagated tags. See [Unity Catalog privileges reference](<../privileges_reference/_index.md>).

## Requirements

- The workspace must be attached to a Unity Catalog metastore.
- [Governed tags](<../governed_tags/_index.md>) must be enabled on the account.
- Supported operations must run on [serverless compute](<../../18_Compute/serverless.md>). Classic compute is not supported.
- A workspace admin must turn on the **Tag propagation** preview. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).
