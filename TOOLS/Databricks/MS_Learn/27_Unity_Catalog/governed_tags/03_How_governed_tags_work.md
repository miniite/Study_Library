---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/governed_tags/03_How_governed_tags_work"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Governed tags - How governed tags work

[← Why use governed tags?](<02_Why_use_governed_tags.md>) · [System governed tags →](<04_System_governed_tags.md>) · section 3/4 of [Governed tags](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to create governed tags, which automatically enforce policies that restrict the ability to create, manage, and use tags.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/](https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Tag policies:** Each governed tag has an associated tag policy that enforces its rules.
- **Enforcement:** Governed tags are enforced at the account level and apply across all workspaces in the account.
- **Permissions:** Permissions determine who can create governed tags, edit their allowed values, and assign them. Users can still create and assign tags that are not governed. For more information, see [Manage permissions on governed tags](<../manage_permissions.md>).
- **Visibility:** Governed tags are marked with a ![Lock icon.](<../../_media/lockicon_bc1464_3ee2a7.svg>) lock icon and grouped under **Governed** in the tag assignment dropdown. Show or hide system tags (marked with a ![Wrench icon.](<../../_media/wrenchicon_11c859_b06f6e.svg>) wrench icon) using the **Include system tags** toggle.

  ![Tag assignment dialog with Governed and Other sections in the key dropdown.](<../../_media/assign_governed_tags_c21843_d53c0c.png>)
- **Inheritance:** All objects within a catalog or schema automatically inherit governed tags that you apply to that catalog or schema, except individual table columns.
- **Governing existing tags:** If you create a governed tag with the same key as tags already assigned to objects, all existing tag assignments with that key automatically become governed. This lets you add governance to tags already in use. See [Governing existing tag assignments](<../manage_governed_tags.md#govern-existing-tags>).
- **Automation:** You can assign governed tags one object at a time, or automate assignment so that tags stay accurate across many assets as your data changes. See [Manual vs. automated tagging](#manual-vs-automated-tagging).

### Manual vs. automated tagging

**Manual tagging** applies a tag to one object at a time in Catalog Explorer or with SQL. Use it for individual objects or one-off changes. See [Apply tags to Unity Catalog securable objects](<../../06_Data_guides/tags/_index.md>).

**Automated tagging** assigns governed tags across many assets for you. Azure Databricks offers several auto-tagging features, each suited to a different job:

| Feature | What it does | What it tags | How it works |
| --- | --- | --- | --- |
| [Data Classification](<../data_classification/_index.md>) | Detects sensitive data using built-in classifiers, such as `class.email_address`, and tags the columns that match. | Columns | AI and regular expressions, evaluated against your data |
| [Custom classifiers](<../data_classification_custom_classifiers/_index.md>) (beta) | Detects data types that are specific to your organization, such as employee IDs or partner codes. | Columns | AI and regular expressions, evaluated against your data |
| [Automate tag assignment](<../automate_tag_assignment/_index.md>) (beta) | Certifies and deprecates assets, flags missing required tags, and assigns sensitivity tiers, based on rules you define. | Tables and volumes | Deterministic rules, evaluated against metadata |
| [Tag propagation](<../tag_propagation/_index.md>) (beta) | Copies a governed tag from a source table or column to the derived objects built from it, so classification stays consistent as data moves. | Tables and columns | Lineage, evaluated when a supported operation runs |
