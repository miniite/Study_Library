---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/manage_branches/02_Create_and_manage_branches_Create"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-branches"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage branches - Create and manage branches - Create a branch

[← Understanding branches](<01_Understanding_branches.md>) · [Create and manage branches - View branches →](<03_Create_and_manage_branches_View_br.md>) · section 2/8 of [Manage branches](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Create and manage branches in Lakebase Postgres projects for development, testing, and production environments.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-branches](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-branches); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To create a branch:

#### UI

1. Navigate to your project's **Branches** page in the Lakebase App.
2. Click **Create branch** and configure your branch options:
   - Enter a branch name (required)
   - Select a branch option (**Branch data and schema** or **Branch data and schema from a past point in time**)
   - Optionally, set an expiration using the **Auto-delete** dropdown: choose a preset (**After 1 hour**, **After 1 day**, or **After 7 days**), a custom value (up to 30 days), or **Never** for no expiration. See [Branch expiration](#expiration) for details.
3. Click **Create** to create the branch.

![Create branch dialog](<../../_media/create_branch_c5f175_a5bf36.png>)

#### Python SDK

Specify an expiration policy using one of the following options in `BranchSpec`:

- `ttl`: A `Duration` object (example: `Duration(seconds=604800)` for 7 days)
- `expire_time`: A specific expiration `datetime`
- `no_expiry=True`: For branches that should never expire

```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.service.postgres import Branch, BranchSpec, Duration

w = WorkspaceClient()

# Create branch with 7-day expiration
branch_spec = BranchSpec(
    ttl=Duration(seconds=604800),  # 7 days
    source_branch="projects/my-project/branches/production"
)

branch = Branch(spec=branch_spec)

result = w.postgres.create_branch(
    parent="projects/my-project",
    branch=branch,
    branch_id="development"
).wait()

print(f"Branch created: {result.name}")
print(f"Expires: {result.status.expire_time}")
```

To create a permanent branch without expiration, set `no_expiry=True` in the `BranchSpec`:

```python
# Create a permanent branch (no expiration)
branch_spec = BranchSpec(
    source_branch="projects/my-project/branches/production",
    no_expiry=True
)

branch = Branch(spec=branch_spec)

result = w.postgres.create_branch(
    parent="projects/my-project",
    branch=branch,
    branch_id="staging"
).wait()

print(f"Branch created: {result.name}")
```

#### Java SDK

Specify an expiration policy using one of the following options in `BranchSpec`:

- `setTtl(Duration)`: A `com.google.protobuf.Duration` object (example: `Duration.newBuilder().setSeconds(604800L).build()` for 7 days)
- `setExpireTime(Timestamp)`: A specific expiration `com.google.protobuf.Timestamp`
- `setNoExpiry(true)`: For branches that should never expire

```java
import com.databricks.sdk.WorkspaceClient;
import com.databricks.sdk.service.postgres.*;
import com.google.protobuf.Duration;

WorkspaceClient w = new WorkspaceClient();

// Create branch with 7-day expiration
BranchSpec branchSpec = new BranchSpec()
    .setTtl(Duration.newBuilder().setSeconds(604800L).build())  // 7 days
    .setSourceBranch("projects/my-project/branches/production");

Branch branch = new Branch().setSpec(branchSpec);

Branch result = w.postgres().createBranch(
    new CreateBranchRequest()
        .setParent("projects/my-project")
        .setBranch(branch)
        .setBranchId("development")
).waitForCompletion();

System.out.println("Branch created: " + result.getName());
System.out.println("Expires: " + result.getStatus().getExpireTime());
```

To create a permanent branch without expiration, set `no_expiry=true` in the `BranchSpec`:

```java
// Create a permanent branch (no expiration)
BranchSpec branchSpec = new BranchSpec()
    .setSourceBranch("projects/my-project/branches/production")
    .setNoExpiry(true);

Branch branch = new Branch().setSpec(branchSpec);

Branch result = w.postgres().createBranch(
    new CreateBranchRequest()
        .setParent("projects/my-project")
        .setBranch(branch)
        .setBranchId("staging")
).waitForCompletion();

System.out.println("Branch created: " + result.getName());
```

#### CLI

Specify an expiration policy using one of the following fields in the `spec` JSON:

- `ttl`: Duration string (example: `"604800s"` for 7 days)
- `expire_time`: ISO 8601 timestamp (example: `"2025-01-15T10:30:00Z"`)
- `no_expiry: true`: For branches that should never expire

```bash
# Create a branch with 7-day expiration
databricks postgres create-branch projects/my-project development \
  --json '{
    "spec": {
      "source_branch": "projects/my-project/branches/production",
      "ttl": "604800s"
    }
  }'

# Create a permanent branch (no expiration)
databricks postgres create-branch projects/my-project staging \
  --json '{
    "spec": {
      "source_branch": "projects/my-project/branches/production",
      "no_expiry": true
    }
  }'
```

#### curl

Specify an expiration policy using one of the following fields in the request body JSON:

- `ttl`: Duration string (example: `"604800s"` for 7 days)
- `expire_time`: ISO 8601 timestamp (example: `"2025-01-15T10:30:00Z"`)
- `no_expiry: true`: For branches that should never expire

```bash
# Create a branch with 7-day expiration
curl -X POST "$WORKSPACE/api/2.0/postgres/projects/my-project/branches?branch_id=development" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "spec": {
      "source_branch": "projects/my-project/branches/production",
      "ttl": "604800s"
    }
  }' | jq

# Create a permanent branch (no expiration)
curl -X POST "$WORKSPACE/api/2.0/postgres/projects/my-project/branches?branch_id=staging" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "spec": {
      "source_branch": "projects/my-project/branches/production",
      "no_expiry": true
    }
  }' | jq
```
