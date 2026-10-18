---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/automate_tag_assignment/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/automate-tag-assignment"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automate tag assignment - Prerequisites

[← overview](<_index.md>) · [Enable tag automations →](<02_Enable_tag_automations.md>) · section 1/4 of [Automate tag assignment](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Build a tag automation that assigns governed tags to Unity Catalog tables and volumes at scale, review its matches with a dry run, notify data owners, and monitor its runs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/automate-tag-assignment](https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/automate-tag-assignment); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before you create an automation, make sure you have the following:

- `USE CATALOG`, `USE SCHEMA`, and `APPLY TAG` on the catalog in the automation's scope. These are checked at the catalog level, so narrowing an automation to specific schemas does not reduce the privileges you need.
- `MANAGE` on the catalog in the automation's scope.
- The `ASSIGN` permission on every governed tag the automation assigns or removes.
- The governed tags you want to assign must already exist with defined allowed values. To create governed tags, see [Create and manage governed tags](<../manage_governed_tags.md>). For more information about governed tag permissions, see [Manage permissions on governed tags](<../manage_permissions.md>).

The **Automations** tab lists only the automations for tags where you have the `ASSIGN` privilege. Account admins have `ASSIGN` on all tags by default and can see every automation. See [Manage permissions on governed tags](<../manage_permissions.md>).
