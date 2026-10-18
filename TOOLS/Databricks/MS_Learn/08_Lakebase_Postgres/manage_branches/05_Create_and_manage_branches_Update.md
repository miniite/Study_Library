---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/manage_branches/05_Create_and_manage_branches_Update"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-branches"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage branches - Create and manage branches - Update branch settings

[← Create and manage branches - Compare branch schemas](<04_Create_and_manage_branches_Compare.md>) · [Create and manage branches - Reset branch from parent →](<06_Create_and_manage_branches_Reset_b.md>) · section 5/8 of [Manage branches](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Create and manage branches in Lakebase Postgres projects for development, testing, and production environments.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-branches](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-branches); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

#### Rename a branch

Renaming a branch is not currently supported from the UI or API. The **Rename branch** option appears in the branch ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) menu in the UI but is disabled.

#### Set as default

Each Lakebase project is created with a default branch called `production`, but you can designate any branch as the default. The default branch is exempt from the [concurrently active compute limit](<../manage_projects.md#concurrent-limit>), ensuring it remains available at all times.

Note

Setting a branch as default is not supported using the API.

To set a branch as default:

1. Navigate to your project's **Branches** page in the Lakebase App.
2. Click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) menu next to the branch you want to set as default.
3. Select **Set as default** and confirm the operation.

#### Set as protected

Protected branches help you safeguard critical branches from accidental modifications or deletions. Protected branches cannot be deleted, reset, or archived due to inactivity. Projects with protected branches and their associated computes also cannot be deleted.

To set a branch as protected:

##### UI

1. Navigate to **Branches** in the Lakebase App and select the branch you want to protect.
2. Click **Protect** and confirm your selection.

![Protect branch](<../../_media/protect_branch_4e3b5e_96994a.png>)

Your branch is now designated as protected, as indicated by the shield icon that appears next to the branch name.

##### Python SDK

```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.service.postgres import Branch, BranchSpec, FieldMask

w = WorkspaceClient()

# Set a branch as protected
branch_name = "projects/my-project/branches/production"

updated_spec = BranchSpec(is_protected=True)
updated_branch = Branch(name=branch_name, spec=updated_spec)
update_mask = FieldMask(field_mask=["spec.is_protected"])

update_op = w.postgres.update_branch(
    name=branch_name,
    branch=updated_branch,
    update_mask=update_mask
)

# Wait for the update to complete
result = update_op.wait()
print(f"Branch {result.name} is now protected: {result.status.is_protected}")
```

To remove protection, set `is_protected=False` in the `BranchSpec`.

##### Java SDK

```java
import com.databricks.sdk.WorkspaceClient;
import com.databricks.sdk.service.postgres.*;
import com.google.protobuf.FieldMask;

WorkspaceClient w = new WorkspaceClient();

// Set a branch as protected
String branchName = "projects/my-project/branches/production";

BranchSpec updatedSpec = new BranchSpec().setIsProtected(true);
Branch updatedBranch = new Branch()
    .setName(branchName)
    .setSpec(updatedSpec);
FieldMask updateMask = FieldMask.newBuilder()
    .addPaths("spec.is_protected")
    .build();

Branch result = w.postgres().updateBranch(
    new UpdateBranchRequest()
        .setName(branchName)
        .setBranch(updatedBranch)
        .setUpdateMask(updateMask)
).waitForCompletion();

System.out.println("Branch " + result.getName() + " is now protected: " +
    result.getStatus().getIsProtected());
```

To remove protection, set `setIsProtected(false)` in the `BranchSpec`.

##### CLI

```bash
# Set a branch as protected
databricks postgres update-branch projects/my-project/branches/production spec.is_protected \
  --json '{
    "spec": {
      "is_protected": true
    }
  }'
```

To remove protection, set `"is_protected": false` in the JSON.

##### curl

```bash
curl -X PATCH "$WORKSPACE/api/2.0/postgres/projects/my-project/branches/production?update_mask=spec.is_protected" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "projects/my-project/branches/production",
    "spec": {
      "is_protected": true
    }
  }' | jq
```

To remove protection, set `"is_protected": false` in the request body.

For complete details about protected branches, including password management for child branches, see [Protected branches](<../protected_branches.md>).

#### Update expiration

You can set an expiration timestamp when creating a branch or update it later.

##### When creating a branch

1. Navigate to your project's **Branches** page in the Lakebase App.
2. Click **Create branch**, enter a branch name (required), configure your branch options, and select an **Auto-delete** option (a preset, a custom value up to 30 days, or **Never** for no expiration).
3. Click **Create**.

##### Update branch expiration

To update or remove an expiration timestamp on an existing branch:

###### UI

1. Navigate to your project's **Branches** page in the Lakebase App.
2. Click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) menu next to the branch and select **Update expiration**.
3. Select a new date and time or uncheck **Expire branch on** to remove the expiration, then click **Save**.

![Update branch expiration](<../../_media/update_branch_expiration_3ce57a_67fe71.png>)

###### Python SDK

```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.service.postgres import Branch, BranchSpec, Duration, FieldMask

w = WorkspaceClient()

# Update branch expiration to 14 days
branch_name = "projects/my-project/branches/development"

branch_spec = BranchSpec(
    is_protected=False,
    ttl=Duration(seconds=1209600)  # 14 days
)
branch = Branch(
    name=branch_name,
    spec=branch_spec
)

result = w.postgres.update_branch(
    name=branch_name,
    branch=branch,
    update_mask=FieldMask(field_mask=["spec.is_protected", "spec.expiration"])
).wait()

print(f"Updated expiration: {result.status.expire_time}")
```

To remove expiration, set `no_expiry=True` in the `BranchSpec` and include `"spec.expiration"` in the update mask.

###### Java SDK

```java
import com.databricks.sdk.WorkspaceClient;
import com.databricks.sdk.service.postgres.*;
import com.google.protobuf.Duration;
import com.google.protobuf.FieldMask;

WorkspaceClient w = new WorkspaceClient();

// Update branch expiration to 14 days
String branchName = "projects/my-project/branches/development";

BranchSpec branchSpec = new BranchSpec()
    .setIsProtected(false)
    .setTtl(Duration.newBuilder().setSeconds(1209600L).build());  // 14 days

Branch branch = new Branch()
    .setName(branchName)
    .setSpec(branchSpec);

Branch result = w.postgres().updateBranch(
    new UpdateBranchRequest()
        .setName(branchName)
        .setBranch(branch)
        .setUpdateMask(FieldMask.newBuilder()
            .addPaths("spec.is_protected")
            .addPaths("spec.expiration")
            .build())
).waitForCompletion();

System.out.println("Updated expiration: " + result.getStatus().getExpireTime());
```

To remove expiration, set `setNoExpiry(true)` in the `BranchSpec` and include `"spec.expiration"` in the update mask.

###### CLI

```bash
# Update branch expiration to 14 days
databricks postgres update-branch projects/my-project/branches/development spec.is_protected,spec.expiration \
  --json '{
    "spec": {
      "is_protected": false,
      "ttl": "1209600s"
    }
  }'
```

To remove expiration, set `"no_expiry": true` in the JSON.

###### curl

```bash
# Update branch expiration to 14 days
curl -X PATCH "$WORKSPACE/api/2.0/postgres/projects/my-project/branches/development?update_mask=spec.is_protected,spec.expiration" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "projects/my-project/branches/development",
    "spec": {
      "is_protected": false,
      "ttl": "1209600s"
    }
  }' | jq
```

To remove expiration, set `"no_expiry": true` in the request body.

##### View branch expiration

To check if a branch has an expiration set, navigate to your project's **Branches** page and click on the desired branch. The expiration information is displayed in the branch details.
