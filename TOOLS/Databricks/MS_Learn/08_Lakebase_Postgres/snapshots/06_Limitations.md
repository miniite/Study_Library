---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/snapshots/06_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/snapshots"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Snapshots - Limitations

[← Delete a snapshot](<05_Delete_a_snapshot.md>) · [overview ↑](<_index.md>) · section 6/6 of [Snapshots](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Create, restore, and manage Lakebase snapshots in the UI or with the API — point-in-time backups for development, testing, and recovery.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/snapshots](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/snapshots); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The snapshots API has the following limitations:

- **Snapshots are immutable.** There is no update operation. The source branch, the point-in-time selector, and the expiration are fixed at creation and can't be changed.
- **No in-place restore.** You restore a snapshot only by creating a new branch from it.
- **Same project, available snapshot.** The source snapshot must be in the `AVAILABLE` state and must belong to the same project as the new branch.
- **Mutually exclusive restore fields.** On the create-branch request, `source_snapshot` can't be combined with `source_branch`, a branch LSN, or a branch timestamp. It can be combined with `replace_existing` to upsert an existing target branch.
- **Terraform.** The provider supports restoring from a snapshot only, through the `source_snapshot` argument on `databricks_postgres_branch`. There is no Terraform resource for creating, listing, or deleting snapshots.
- **Beta availability.** The snapshots API is in Beta and available to all Lakebase workspaces.

## Related

- [Branches](<../branches/_index.md>) — How branching works in Lakebase
- [Lakebase API guide](<../api_usage/_index.md>) — Authentication, resource naming, and long-running operations
