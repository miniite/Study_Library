---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/snapshots"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/snapshots"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Snapshots

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/snapshots)

<!-- explainer:start -->
> **From Microsoft Learn** - Create, restore, and manage Lakebase snapshots in the UI or with the API — point-in-time backups for development, testing, and recovery.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/snapshots](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/snapshots); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A snapshot is a point-in-time capture of a project's root branch, including the schema and all data. Lakebase creates snapshots instantly with minimal performance impact. Use them as a backup or restore point.

You can create, restore, and manage snapshots in the Lakebase App, or work with them programmatically using the snapshots API from the Python SDK, Java SDK, Databricks CLI, or curl. Terraform can restore from a snapshot by creating a branch. Where an operation is available more than one way, the instructions are shown together as tabs.

Note

Starting June 1, 2026, snapshot storage is billable for Lakebase. See [Snapshot storage costs](#snapshot-costs).

## Sections (read in order)

1. [When to use snapshots + Create a snapshot](<01_When_to_use_snapshots_Create_a_sna.md>)
2. [Create a backup schedule](<02_Create_a_backup_schedule.md>)
3. [Get and list snapshots](<03_Get_and_list_snapshots.md>)
4. [Restore from a snapshot](<04_Restore_from_a_snapshot.md>)
5. [Delete a snapshot](<05_Delete_a_snapshot.md>)
6. [Limitations](<06_Limitations.md>)
