---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/automate_tag_assignment/02_Enable_tag_automations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/automate-tag-assignment"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automate tag assignment - Enable tag automations

[← Prerequisites](<01_Prerequisites.md>) · [Create or edit an automation →](<03_Create_or_edit_an_automation.md>) · section 2/4 of [Automate tag assignment](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Build a tag automation that assigns governed tags to Unity Catalog tables and volumes at scale, review its matches with a dry run, notify data owners, and monitor its runs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/automate-tag-assignment](https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/automate-tag-assignment); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Tag automations are enabled by default in most workspaces. If you don't see the **Automations** tab on the **Governed Tags** page, a workspace admin can enable the preview:

1. As a workspace admin, click your username in the top bar of the workspace.
2. From the menu, select **Previews**.
3. Find the **Tag automations** preview and use the toggle ![Toggle control in On position.](<../../_media/toggle_on_2cd675_cc1dfd.png>) to enable it.

For more information about managing previews, see  [Manage workspace-level previews](<../../25_Administration/manage_previews.md#workspace>).

Note

Preview features are not covered by compliance certifications. In workspaces with the [compliance security profile](<../../26_Security_compliance/enhanced_security_compliance/_index.md>) enabled, the **Tag automations** preview might not appear on the **Previews** page. For the previews you can enable in these workspaces, see the **Regional support for features** table on the applicable compliance standard page, listed in [Compliance security profile](<../../26_Security_compliance/security_profile.md>).
