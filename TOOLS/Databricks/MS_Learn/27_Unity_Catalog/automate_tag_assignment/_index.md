---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/automate_tag_assignment"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/automate-tag-assignment"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automate tag assignment

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/automate-tag-assignment)

<!-- explainer:start -->
> **From Microsoft Learn** - Build a tag automation that assigns governed tags to Unity Catalog tables and volumes at scale, review its matches with a dry run, notify data owners, and monitor its runs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/automate-tag-assignment](https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/automate-tag-assignment); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

This page explains how to create and manage tag automations, which assign governed tags to Unity Catalog tables and volumes at scale. For an overview of governed tags, see [Governed tags](<../governed_tags/_index.md>).

An automation encodes your business rules by conditions you set, then assigns or removes governed tags on the matching assets. After creating an automation, Azure Databricks keeps the tags accurate as your data and metadata change.

You can create an automation manually in Catalog Explorer, or use Genie to build an automation by describing your rule in natural language:

![The Definition step of the Create automation wizard, with a filled-in prompt describing a rule that tags tables as restricted when their columns carry sensitive classification tags, on a daily schedule.](<../../_media/populated_genie_prompt_amm_157cc5_e5da2a.png>)

Admins automate tag assignment for a range of governance workflows, including:

- **Certifying** trusted data that meets your readiness criteria.
- **Deprecating** stale data that is no longer maintained or queried.
- **Rolling up column sensitivity** to a table-level sensitivity tier, as in the example above.
- **Flagging assets that are missing required tags**, then notifying their owners.
- **Cleaning up outdated tags** that no longer apply.

Because automations use governed tags, every tag they assign conforms to the same allowed values and permissions that govern manual tagging.

To automatically detect and tag sensitive data in columns, use [Data Classification](<../data_classification/_index.md>) instead. To compare all the auto-tagging features, see [Manual vs. automated tagging](<../governed_tags/03_How_governed_tags_work.md#manual-vs-automated-tagging>).

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [Enable tag automations](<02_Enable_tag_automations.md>)
3. [Create or edit an automation](<03_Create_or_edit_an_automation.md>)
4. [Limitations](<04_Limitations.md>)
