---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/snapshots/03_Get_and_list_snapshots"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/snapshots"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Snapshots - Get and list snapshots

[← Create a backup schedule](<02_Create_a_backup_schedule.md>) · [Restore from a snapshot →](<04_Restore_from_a_snapshot.md>) · section 3/6 of [Snapshots](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Create, restore, and manage Lakebase snapshots in the UI or with the API — point-in-time backups for development, testing, and recovery.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/snapshots](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/snapshots); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

View your snapshots on the **Backup & Restore** page in the Lakebase App, or retrieve them programmatically with the API.

### List snapshots

#### UI

On the **Backup & Restore** page in the Lakebase App, your snapshots are listed by date, showing each snapshot's date and size. Scheduled snapshots appear in the same list with a label indicating they were created automatically.

#### Python SDK

```python
from databricks.sdk import WorkspaceClient

w = WorkspaceClient()

for snapshot in w.postgres.list_snapshots(parent="projects/my-project"):
    print(f"Snapshot: {snapshot.name}")
```

#### Java SDK

```java
import com.databricks.sdk.WorkspaceClient;
import com.databricks.sdk.service.postgres.Snapshot;

WorkspaceClient w = new WorkspaceClient();

for (Snapshot snapshot : w.postgres().listSnapshots("projects/my-project")) {
    System.out.println("Snapshot: " + snapshot.getName());
}
```

#### CLI

```bash
databricks postgres list-snapshots projects/my-project --output json | jq
```

#### curl

List the snapshots in a project. Use `page_size` and `page_token` to page through results. An empty `next_page_token` indicates the last page:

```bash
curl "$WORKSPACE/api/2.0/postgres/projects/my-project/snapshots?page_size=20" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" | jq
```

```json
{
  "snapshots": [{ "name": "projects/my-project/snapshots/my-snapshot" }],
  "next_page_token": ""
}
```

### Get a single snapshot

Fetch one snapshot's details by its ID. Unlike create and delete, get returns the `Snapshot` resource directly (it is not a long-running operation). On reads, expiration is reported as either `expire_time` or `no_expiry`.

#### Python SDK

```python
from databricks.sdk import WorkspaceClient

w = WorkspaceClient()

snapshot = w.postgres.get_snapshot(name="projects/my-project/snapshots/my-snapshot")

print(f"Snapshot: {snapshot.name}")
print(f"Source branch: {snapshot.status.source_branch}")
print(f"Full size: {snapshot.status.full_size_bytes} bytes")
```

#### Java SDK

```java
import com.databricks.sdk.WorkspaceClient;
import com.databricks.sdk.service.postgres.Snapshot;

WorkspaceClient w = new WorkspaceClient();

Snapshot snapshot = w.postgres().getSnapshot("projects/my-project/snapshots/my-snapshot");

System.out.println("Snapshot: " + snapshot.getName());
System.out.println("Full size: " + snapshot.getStatus().getFullSizeBytes() + " bytes");
```

#### CLI

```bash
databricks postgres get-snapshot projects/my-project/snapshots/my-snapshot --output json | jq
```

#### curl

```bash
curl "$WORKSPACE/api/2.0/postgres/projects/my-project/snapshots/my-snapshot" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" | jq
```
