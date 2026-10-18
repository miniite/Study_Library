---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/manage_branches/03_Create_and_manage_branches_View_br"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-branches"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage branches - Create and manage branches - View branches

[← Create and manage branches - Create a branch](<02_Create_and_manage_branches_Create.md>) · [Create and manage branches - Compare branch schemas →](<04_Create_and_manage_branches_Compare.md>) · section 3/8 of [Manage branches](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Create and manage branches in Lakebase Postgres projects for development, testing, and production environments.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-branches](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-branches); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

#### View in UI

To view all branches in your Lakebase project, select your project in the Lakebase App and navigate to **Branches** in the left navigation.

The branches table displays key information about each branch:

![Branches table](<../../_media/branches_table_cd54f7_586e68.png>)

The branches page shows a comprehensive table with information about each branch in your project:

| Column | Description |
| --- | --- |
| **Branch** | The branch name. The default branch shows a "DEFAULT" label. |
| **Parent** | Indicates the parent branch from which this branch was created, helping you track your branch hierarchy. |
| **Active time** | Number of hours the branch's compute has been active. |
| **Primary compute** | Shows the current compute size and status (such as IDLE or ACTIVE) for the branch's compute. |
| **Data size** | The size of the branch's data. Doesn't include history. |
| **Created by** | The user or service that created the branch. |
| **Last active** | Shows when the branch's compute was last active. |

Click any branch in the table to view the branch overview page, which displays detailed information about the selected branch:

![Branch overview page](<../../_media/branch_overview_af7486_5dde4d.png>)

The branch overview page displays detailed information at the top, including key metrics and metadata:

| Field | Description |
| --- | --- |
| **ID** | The unique branch identifier (with br- prefix) |
| **Created on** | The date and time when the branch was created |
| **Compute hours** | Total compute hours used by the branch |
| **Active hours** | Compute hours used since a specific date |
| **Data size** | The size of the branch's data (doesn't include history) |
| **Created by** | The user who created the branch |

The branch overview page includes several tabs for managing different aspects of the branch:

| Tab | Description |
| --- | --- |
| **Computes** | View and manage the primary compute for the branch. See [Manage computes](<../manage_computes/_index.md>). |
| **Roles & Databases** | Manage database roles and databases associated with the branch. See [Manage databases](<../manage_databases.md>) and [Manage roles](<../manage_roles/_index.md>). |
| **Child branches** | View any branches that were created from this branch |

#### Get a branch programmatically

To get details about a specific branch using the Postgres API:

##### Python SDK

```python
from databricks.sdk import WorkspaceClient

w = WorkspaceClient()

# Get branch details
branch = w.postgres.get_branch(
    name="projects/my-project/branches/development"
)

print(f"Branch: {branch.name}")
print(f"Protected: {branch.status.is_protected}")
print(f"Default: {branch.status.default}")
print(f"State: {branch.status.current_state}")
print(f"Size: {branch.status.logical_size_bytes} bytes")
```

##### Java SDK

```java
import com.databricks.sdk.WorkspaceClient;
import com.databricks.sdk.service.postgres.Branch;

WorkspaceClient w = new WorkspaceClient();

// Get branch details
Branch branch = w.postgres().getBranch("projects/my-project/branches/development");

System.out.println("Branch: " + branch.getName());
System.out.println("Protected: " + branch.getStatus().getIsProtected());
System.out.println("Default: " + branch.getStatus().getDefault());
System.out.println("State: " + branch.getStatus().getCurrentState());
System.out.println("Size: " + branch.getStatus().getLogicalSizeBytes() + " bytes");
```

##### CLI

```bash
# Get branch details
databricks postgres get-branch projects/my-project/branches/development --output json | jq
```

##### curl

```bash
curl "$WORKSPACE/api/2.0/postgres/projects/my-project/branches/development" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" | jq
```

#### List programmatically

To list all branches in a project using the Postgres API:

##### Python SDK

```python
from databricks.sdk import WorkspaceClient

w = WorkspaceClient()

# List all branches in a project
project_name = "projects/my-project"
branches = list(w.postgres.list_branches(parent=project_name))

for branch in branches:
    print(f"Branch: {branch.name}")
    print(f"  Default: {branch.status.default}")
    print(f"  Protected: {branch.status.is_protected}")
```

##### Java SDK

```java
import com.databricks.sdk.WorkspaceClient;
import com.databricks.sdk.service.postgres.*;

WorkspaceClient w = new WorkspaceClient();

// List all branches in a project
String projectName = "projects/my-project";

for (Branch branch : w.postgres().listBranches(projectName)) {
    System.out.println("Branch: " + branch.getName());
    System.out.println("  Default: " + branch.getStatus().getDefault());
    System.out.println("  Protected: " + branch.getStatus().getIsProtected());
}
```

##### CLI

```bash
# List all branches in a project
databricks postgres list-branches projects/my-project --output json | jq
```

##### curl

```bash
curl "$WORKSPACE/api/2.0/postgres/projects/my-project/branches" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" \
  -H "Content-Type: application/json" | jq
```
