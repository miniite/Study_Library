---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/automate_tag_assignment/04_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/automate-tag-assignment"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automate tag assignment - Limitations

[← Create or edit an automation](<03_Create_or_edit_an_automation.md>) · [overview ↑](<_index.md>) · section 4/4 of [Automate tag assignment](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Build a tag automation that assigns governed tags to Unity Catalog tables and volumes at scale, review its matches with a dry run, notify data owners, and monitor its runs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/automate-tag-assignment](https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/automate-tag-assignment); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Tag automations have the following limitations during Beta:

- An automation targets only tables or only volumes. To manage both tables and volumes, create a separate automation for each.
- An automation is scoped to a single catalog. It cannot span multiple catalogs or an entire metastore.
- An automation's scope covers all table types: `MANAGED`, `EXTERNAL`, `VIEW`, `MATERIALIZED_VIEW`, `STREAMING_TABLE`, and `FOREIGN`. Automations cannot be scoped to specific table types.
- Recurring automation results typically land within 24 hours. Custom or event-based schedules are not available.
- Scope and action cannot be changed after you create an automation. To change either one, create a new automation.
- Each run processes a maximum of 500 matching assets.
- An automation can assign or remove a maximum of 5 governed tags. Each governed tag can only be assigned or removed once per automation.

## Troubleshooting

- **The automation matches no assets.** Check that the scope includes the catalog and schemas that hold your assets, and that your conditions are not too restrictive. Use a dry run to preview matches.
- **A run partially failed.** Tags applied to some assets but not others, usually because you lack `ASSIGN` on a governed tag or `APPLY TAG` on an asset. Open the run to see the outcome for each asset, fix the permission, then run the automation again.
- **A run is taking a long time.** Larger scopes take longer to complete. If a run has not finished after a few hours, check the run history for a failure.

## Additional resources

- [Governed tags](<../governed_tags/_index.md>)
- [Manage permissions on governed tags](<../manage_permissions.md>)
- [Flag data as certified or deprecated](<../certify_deprecate_data.md>)
