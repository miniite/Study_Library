---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/snapshots/01_When_to_use_snapshots_Create_a_sna"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/snapshots"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Snapshots - When to use snapshots + Create a snapshot

[← overview](<_index.md>) · [Create a backup schedule →](<02_Create_a_backup_schedule.md>) · section 1/6 of [Snapshots](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Create, restore, and manage Lakebase snapshots in the UI or with the API — point-in-time backups for development, testing, and recovery.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/snapshots](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/snapshots); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## When to use snapshots

Snapshots are useful for regular backups or before making schema changes or other potentially destructive operations. They provide a quick way to create restore points that you can restore from if needed.

## Create snapshots manually

Snapshots capture the state of your branch at a point in time. You can create snapshots manually on root branches only. Manual snapshots are limited to 10 per project (see [Project limits](<../manage_projects.md#limits>)). You can restore to these snapshots from any branch in your project.

Snapshots are created instantly and are useful before making significant changes to your schema or data.

### UI

Go to your project in the Lakebase App and select **Backup & Restore** in the branch navigation. Click **Create snapshot** to capture the current state of your data.

![SQL Editor with preloaded sample SQL](<../../_media/create_snapshot_2e58c9_f3c870.png>)

### Python SDK

`create_snapshot` returns a long-running operation. Call `.wait()` to block until the snapshot is available. The result is the `Snapshot`. `source_branch` is required, and so is an expiration: set exactly one of `ttl`, `expire_time`, or `no_expiry`. Optionally pin a point in time with `source_branch_lsn` or `source_branch_time`.

```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.service.postgres import Snapshot, SnapshotSpec, Duration

w = WorkspaceClient()

snapshot = Snapshot(
    spec=SnapshotSpec(
        source_branch="projects/my-project/branches/main",
        ttl=Duration(seconds=604800),  # 7 days
    )
)

result = w.postgres.create_snapshot(
    parent="projects/my-project",
    snapshot=snapshot,
    snapshot_id="my-snapshot",
).wait()

print(f"Snapshot created: {result.name}")
```

### Java SDK

```java
import com.databricks.sdk.WorkspaceClient;
import com.databricks.sdk.service.postgres.*;
import com.google.protobuf.Duration;

WorkspaceClient w = new WorkspaceClient();

SnapshotSpec spec = new SnapshotSpec()
    .setSourceBranch("projects/my-project/branches/main")
    .setTtl(Duration.newBuilder().setSeconds(604800L).build());  // 7 days

Snapshot snapshot = new Snapshot().setSpec(spec);

Snapshot result = w.postgres().createSnapshot(
    new CreateSnapshotRequest()
        .setParent("projects/my-project")
        .setSnapshot(snapshot)
        .setSnapshotId("my-snapshot")
).waitForCompletion();

System.out.println("Snapshot created: " + result.getName());
```

### CLI

The `snapshot_id` is a positional argument after the project. The spec maps to the `--json` body:

```bash
databricks postgres create-snapshot projects/my-project my-snapshot \
  --json '{
    "spec": {
      "source_branch": "projects/my-project/branches/main",
      "ttl": "604800s"
    }
  }'
```

### curl

Creating a snapshot is a long-running operation. The request returns an operation that you poll until it completes. The completed operation unpacks to the `Snapshot` resource. In practice the snapshot becomes `AVAILABLE` promptly.

The snapshot spec requires a `source_branch`. Configure the point in time and expiration as follows:

- **Point in time** (optional): set either `source_branch_lsn` or `source_branch_time` (mutually exclusive). Omit both to snapshot the current head of the branch.
- **Expiration** (required): set exactly one of `expire_time` (an RFC 3339 timestamp that must be in the future), `ttl` (a duration in seconds, such as `"604800s"`), or `no_expiry: true`.

The `snapshot_id` is required, is chosen by you, and cannot be changed after creation.

1. Send the create request. The `snapshot_id` goes in the query string, and the spec maps to the request body:

   ```bash
   curl -X POST "$WORKSPACE/api/2.0/postgres/projects/my-project/snapshots?snapshot_id=my-snapshot" \
     -H "Authorization: Bearer ${DATABRICKS_TOKEN}" \
     -H "Content-Type: application/json" \
     -d '{
       "spec": {
         "source_branch": "projects/my-project/branches/main",
         "source_branch_lsn": "16/B374D848",
         "ttl": "604800s"
       }
     }'
   ```

   The response is a long-running operation:

   ```json
   {
     "name": "projects/my-project/operations/<operation-id>",
     "done": false
   }
   ```
2. Poll the operation until `done` is `true`:

   ```bash
   curl "$WORKSPACE/api/2.0/postgres/projects/my-project/operations/<operation-id>" \
     -H "Authorization: Bearer ${DATABRICKS_TOKEN}" | jq
   ```

   When complete, the operation's `response` unpacks to the `Snapshot`:

   ```json
   {
     "name": "projects/my-project/operations/<operation-id>",
     "done": true,
     "response": {
       "@type": "type.googleapis.com/databricks.postgres.v1.Snapshot",
       "name": "projects/my-project/snapshots/my-snapshot",
       "status": {
         "full_size_bytes": "10485760",
         "diff_size_bytes": "524288"
       }
     }
   }
   ```

   Size fields are `int64` values serialized as strings.
3. Confirm the snapshot is available by getting it directly.

For more information about long-running operations, see [Long-running operations](<../api_usage/_index.md>).
