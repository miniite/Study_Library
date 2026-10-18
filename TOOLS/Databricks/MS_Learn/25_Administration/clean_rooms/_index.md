---
id: "TOOLS/Databricks/MS_Learn/25_Administration/clean_rooms"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/clean-rooms"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Clean room events system table reference

**Learn page, split into 4 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/clean-rooms)

<!-- explainer:start -->
> **From Microsoft Learn** - A reference guide for using the clean room system table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/clean-rooms](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/clean-rooms); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This system table is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

The clean room events table records actions taken by you or your collaborators on clean rooms in your account. This table includes regional data from across your account.

For more information on clean rooms, see [What is Azure Databricks Clean Rooms?](<../../10_Data_sharing/clean_rooms/_index.md>).

**Table path**: This system table is located at `system.access.clean_room_events`.

## Sections (read in order)

1. [Clean room events system table schema](<01_Clean_room_events_system_table_sch.md>)
2. [Logged clean room events](<02_Logged_clean_room_events.md>)
3. [Clean room asset review events](<03_Clean_room_asset_review_events.md>)
4. [Sample queries](<04_Sample_queries.md>)
