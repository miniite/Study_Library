---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/manage_branches/07_Create_and_manage_branches_Delete"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-branches"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage branches - Create and manage branches - Delete a branch

[← Create and manage branches - Reset branch from parent](<06_Create_and_manage_branches_Reset_b.md>) · [Automatic branch archiving →](<08_Automatic_branch_archiving.md>) · section 7/8 of [Manage branches](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/8)** - Create and manage branches in Lakebase Postgres projects for development, testing, and production environments.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-branches](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-branches); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Deleting a branch is a permanent action that cannot be undone. Deleting a branch also removes:

- All databases that belong to the branch
- All roles associated with the branch
- The compute resources associated with the branch
- All data and changes specific to that branch

You cannot delete a branch that has child branches. The child branches must be deleted first.

To delete a branch:

#### UI

1. Navigate to your project's **Branches** page in the Lakebase App.
2. Click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) menu next to the branch you want to delete and select **Delete branch**.
3. Enter the branch name to confirm deletion and click **Delete**.

#### Python SDK

```python
from databricks.sdk import WorkspaceClient

w = WorkspaceClient()

# Delete branch
w.postgres.delete_branch(
    name="projects/my-project/branches/development"
).wait()

print("Branch deleted")
```

The delete operation is asynchronous. The `.wait()` method blocks until the deletion is complete. All branch resources (databases, roles, computes, and data) will be permanently deleted.

#### Java SDK

```java
import com.databricks.sdk.WorkspaceClient;

WorkspaceClient w = new WorkspaceClient();

// Delete branch
w.postgres().deleteBranch("projects/my-project/branches/development")
    .waitForCompletion();

System.out.println("Branch deleted");
```

The delete operation is asynchronous. The `waitForCompletion()` method blocks until the deletion is complete. All branch resources (databases, roles, computes, and data) will be permanently deleted.

#### CLI

```bash
# Delete a branch
databricks postgres delete-branch projects/my-project/branches/development
```

This command returns immediately. The branch and all its resources will be permanently deleted.

#### curl

```bash
curl -X DELETE "$WORKSPACE/api/2.0/postgres/projects/my-project/branches/development" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" | jq
```

**Response:**

```json
{
  "name": "projects/my-project/branches/development/operations/...",
  "done": true,
  "response": {
    "@type": "type.googleapis.com/google.protobuf.Empty"
  }
}
```
