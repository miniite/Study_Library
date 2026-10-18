---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/snapshots/05_Delete_a_snapshot"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/snapshots"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Snapshots - Delete a snapshot

[← Restore from a snapshot](<04_Restore_from_a_snapshot.md>) · [Limitations →](<06_Limitations.md>) · section 5/6 of [Snapshots](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Create, restore, and manage Lakebase snapshots in the UI or with the API — point-in-time backups for development, testing, and recovery.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/snapshots](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/snapshots); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Deleted snapshots can't be recovered.

### UI

On the **Backup & Restore** page in the Lakebase App, find the snapshot in the list, open its ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) kebab menu, and select **Delete snapshot**.

### Python SDK

Deleting a snapshot is a long-running operation. Call `.wait()` to block until it completes.

```python
from databricks.sdk import WorkspaceClient

w = WorkspaceClient()

w.postgres.delete_snapshot(name="projects/my-project/snapshots/my-snapshot").wait()

print("Snapshot deleted")
```

### Java SDK

```java
import com.databricks.sdk.WorkspaceClient;

WorkspaceClient w = new WorkspaceClient();

w.postgres().deleteSnapshot("projects/my-project/snapshots/my-snapshot")
    .waitForCompletion();

System.out.println("Snapshot deleted");
```

### CLI

```bash
databricks postgres delete-snapshot projects/my-project/snapshots/my-snapshot
```

### curl

Deleting a snapshot is a long-running operation. The request returns an operation. The completed operation's response is empty.

```bash
curl -X DELETE "$WORKSPACE/api/2.0/postgres/projects/my-project/snapshots/my-snapshot" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" | jq
```

Poll the returned operation until `done` is `true`.

## Snapshot storage costs

Starting June 1, 2026, snapshot storage is billable for Lakebase.

Billing is based on the type of snapshot:

- Manual snapshots are charged as full snapshots.
- Scheduled snapshots are charged as full snapshots for the first snapshot in a schedule, then as incremental (delta) storage for subsequent scheduled snapshots.

The size of each snapshot is shown on the **Backup & Restore** page. For pricing details, see the [Lakebase pricing page](https://www.databricks.com/product/pricing/lakebase).
