---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/snapshots/04_Restore_from_a_snapshot"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/snapshots"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Snapshots - Restore from a snapshot

[← Get and list snapshots](<03_Get_and_list_snapshots.md>) · [Delete a snapshot →](<05_Delete_a_snapshot.md>) · section 4/6 of [Snapshots](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Create, restore, and manage Lakebase snapshots in the UI or with the API — point-in-time backups for development, testing, and recovery.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/snapshots](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/snapshots); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To use a snapshot, restore it by creating a new branch from it. There is no in-place restore: your current branch is left unchanged, and a **new root branch** is created with the snapshot data.

### UI

On the **Backup & Restore** page in the Lakebase App, snapshots are listed by date. Find the snapshot you want to restore and click **Restore**. A confirmation dialog appears explaining what will happen: the restore occurs instantly, your current branch remains unchanged, and a new branch will be created with a name like `branch_from_snapshot_` followed by the snapshot date and time. Confirm that you want to perform the operation by clicking **Restore**. A **new root branch** is created with the snapshot data. Your current branch is left unchanged.

After the restore completes, you see a success message and the **Branch overview** page for the new branch. The section titled **Connect to the new branch to preview restored data** explains that you can connect from your application or client to verify the restored data.

![Branch overview after restoring from a snapshot](<../../_media/branch_overview_after_restore_6e0c55_58e997.png>)

Click **Get connection details** to open a dialog with the new branch's connection information: branch, compute, database, role, and a connection string you can copy. The branch's compute may show as "Pending" while it starts. Once it is active, you can use the connection string to connect.

Other things you can do with your new branch:

- **Preview the data.** Use the new branch's connection details to check the data and confirm the restore before changing your application configuration. See [Connect to your database](<../connect_overview.md>).
- **Rename the branch.** Give the branch a clearer name from the branch overview or branches list. See [Update branch settings](<../manage_branches/_index.md>).
- **Set as default.** If you are satisfied with the restored data, you can make this branch the project's default branch. See [Set as default](<../manage_branches/_index.md>).
- **Point your application to the new branch.** Once you are sure the data is correct, update your application's connection settings to use this branch's connection details.
- **Remove or keep the previous branch.** You can delete the branch you were using before if you no longer need it, or keep it as a backup. See [Delete a branch](<../manage_branches/_index.md>).

You can manage the new branch and all project branches from the project's **Branches** page, where the restored branch appears as a root branch alongside your other branches.

### Python SDK

There is no standalone restore operation. Create a branch with `source_snapshot` set to the snapshot's resource name. This routes branch creation through the restore path, producing a new root branch with the snapshot's data. `source_snapshot` is mutually exclusive with `source_branch`, `source_branch_lsn`, and `source_branch_time`, and the branch still requires an expiration (`no_expiry`, `ttl`, or `expire_time`). Setting `replace_existing: true` together with `source_snapshot` upserts an existing target branch, an idempotent restore.

```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.service.postgres import Branch, BranchSpec

w = WorkspaceClient()

branch = Branch(
    spec=BranchSpec(
        source_snapshot="projects/my-project/snapshots/my-snapshot",
        no_expiry=True,
    )
)

result = w.postgres.create_branch(
    parent="projects/my-project",
    branch=branch,
    branch_id="restored-branch",
).wait()

print(f"Branch created: {result.name}")
```

### Java SDK

```java
import com.databricks.sdk.WorkspaceClient;
import com.databricks.sdk.service.postgres.*;

WorkspaceClient w = new WorkspaceClient();

BranchSpec spec = new BranchSpec()
    .setSourceSnapshot("projects/my-project/snapshots/my-snapshot")
    .setNoExpiry(true);

Branch branch = new Branch().setSpec(spec);

Branch result = w.postgres().createBranch(
    new CreateBranchRequest()
        .setParent("projects/my-project")
        .setBranch(branch)
        .setBranchId("restored-branch")
).waitForCompletion();

System.out.println("Branch created: " + result.getName());
```

### CLI

```bash
databricks postgres create-branch projects/my-project restored-branch \
  --json '{
    "spec": {
      "source_snapshot": "projects/my-project/snapshots/my-snapshot",
      "no_expiry": true
    }
  }'
```

### Terraform

Restore from a snapshot by declaring a `databricks_postgres_branch` with `source_snapshot` set in its `spec`. Terraform support for snapshots is limited to this restore path — there is no Terraform resource for creating, listing, or deleting snapshots.

```hcl
resource "databricks_postgres_branch" "restored" {
  branch_id = "restored-branch"
  parent    = "projects/my-project"
  spec = {
    source_snapshot = "projects/my-project/snapshots/my-snapshot"
    no_expiry       = true
  }
}
```

### curl

There is no standalone restore operation. To restore a snapshot, create a new branch and set `source_snapshot` on the branch spec to the snapshot's resource name. This routes the branch creation through the restore path, producing a new root branch that contains the snapshot's data. Your existing branches are unchanged.

`source_snapshot` is mutually exclusive with `source_branch`, `source_branch_lsn`, and `source_branch_time`. Setting `replace_existing: true` together with `source_snapshot` upserts an existing target branch, an idempotent restore. The referenced snapshot must be `AVAILABLE` and belong to the same project as the new branch.

1. Create the branch from the snapshot. The `branch_id` goes in the query string:

   ```bash
   curl -X POST "$WORKSPACE/api/2.0/postgres/projects/my-project/branches?branch_id=restored-branch" \
     -H "Authorization: Bearer ${DATABRICKS_TOKEN}" \
     -H "Content-Type: application/json" \
     -d '{
       "spec": {
         "source_snapshot": "projects/my-project/snapshots/my-snapshot",
         "no_expiry": true
       }
     }'
   ```
2. Poll the returned operation until `done` is `true`. The completed operation unpacks to the new `Branch`.
3. Connect to the new branch to verify the restored data before pointing your application at it. See [Create a branch](<../manage_branches/_index.md>) and [Connect to your database](<../connect_overview.md>).
