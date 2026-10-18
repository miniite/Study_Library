---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/api_usage/03_Common_patterns"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/api-usage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakebase API guide - Common patterns

[← Available endpoints](<02_Available_endpoints.md>) · [overview ↑](<_index.md>) · section 3/3 of [Lakebase API guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Overview of the Lakebase API for managing projects programmatically using the REST API, Databricks CLI, and Databricks SDKs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/api-usage](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/api-usage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Resource naming

Resources follow a hierarchical naming pattern where child resources are scoped to their parent.

Projects use this format:

```
projects/{project_id}
```

Child resources like operations are nested under their parent project:

```
projects/{project_id}/operations/{operation_id}
```

This means you need the parent project ID to access operations or other child resources.

**Resource IDs:**

When creating resources, you must provide a resource ID (like `my-app`) for the `project_id`, `branch_id`, or `endpoint_id` parameter. This ID becomes part of the resource path in API calls (such as `projects/my-app/branches/development`).

You can optionally provide a `display_name` to give your resource a more descriptive label. If you don't specify a display name, the system uses your resource ID as the display name.

Tip

To locate a project in the Lakebase App, look for its display name in the projects list. If you didn't provide a custom display name when creating the project, search for your `project_id` (such as "my-app").

Note

Resource IDs cannot be changed after creation.

**Requirements:**

- Must be 1-63 characters long
- Lowercase letters, digits, and hyphens only
- Cannot start or end with a hyphen
- Examples: `my-app`, `analytics-db`, `customer-123`

### Long-running operations (LROs)

Create, update, and delete operations return a `databricks.longrunning.Operation` object that provides a completion status.

**Example operation response:**

```json
{
  "name": "projects/my-project/operations/<operation-id>",
  "done": false
}
```

**Poll for completion using GetOperation:**

#### Python SDK

```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.service.postgres import Project, ProjectSpec

w = WorkspaceClient()

# Start an operation
operation = w.postgres.create_project(
    project=Project(spec=ProjectSpec(pg_version=17)),
    project_id="my-project",
)

# Wait for completion
result = operation.wait()
print(f"Operation completed: {result.name}")
```

#### Java SDK

```java
import com.databricks.sdk.WorkspaceClient;
import com.databricks.sdk.service.postgres.*;

WorkspaceClient w = new WorkspaceClient();

// Start an operation
CreateProjectOperation operation = w.postgres().createProject(
    new CreateProjectRequest()
        .setProjectId("my-project")
        .setProject(new Project()
            .setSpec(new ProjectSpec()
                .setPgVersion(17L)))
);

// Wait for completion
Project result = operation.waitForCompletion();
System.out.println("Operation completed: " + result.getName());
```

#### CLI

The CLI automatically waits for operations to complete by default. Use `--no-wait` to return immediately:

```bash
databricks postgres create-project my-project --no-wait \
  --json '{"spec": {"pg_version": 17}}'
```

#### curl

```bash
# Poll the operation
curl "$WORKSPACE/api/2.0/postgres/projects/my-project/operations/<operation-id>" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" | jq '.done'
```

Poll every few seconds until `done` is `true`.

### Update masks

Update operations require an `update_mask` parameter specifying which fields to modify. This prevents accidentally overwriting unrelated fields.

**Format differences:**

| Method | Format | Example |
| --- | --- | --- |
| REST API | Query parameter | `?update_mask=spec.display_name` |
| Python SDK | FieldMask object | `update_mask=FieldMask(field_mask=["spec.display_name"])` |
| CLI | Positional argument | `update-project NAME spec.display_name` |

### Error handling

The Lakebase API returns standard HTTP status codes.

#### 409: Conflicting operations

Lakebase can return a `409 Conflict` error for several reasons:

- An internal maintenance operation is in progress on the project.
- The project has reached its concurrent operations limit.
- Your own API requests overlap. For example, creating a branch before a previous branch creation has finished.

**What it means:**

Lakebase sometimes schedules maintenance operations on projects. If a client request arrives while one of these operations is in progress, Lakebase rejects the new request with a `409 Conflict` error. You may also get that response when the project is at capacity or your API calls overlap.

This is expected behavior. Clients should be prepared to retry requests when this error occurs.

**What to do:**

Retry the request. When the internal operation completes or capacity frees up, Lakebase accepts new requests for the project.

Use exponential backoff for retries: wait a short interval before the first retry, then double the wait on each subsequent attempt. A starting interval of 100 milliseconds with a maximum of 30 seconds is a reasonable default.

##### Python SDK

```python
import time
from databricks.sdk import WorkspaceClient
from databricks.sdk.errors import ResourceConflict
from databricks.sdk.service.postgres import Branch, BranchSpec

w = WorkspaceClient()

def retry_on_conflict(fn, max_attempts=5, base_delay=0.1):
    """Retry a Lakebase API call when a conflicting operation is in progress."""
    for attempt in range(max_attempts):
        try:
            return fn()
        except ResourceConflict:
            if attempt == max_attempts - 1:
                raise
            wait = base_delay * (2 ** attempt)
            print(f"Conflicting operation in progress. Retrying in {wait}s...")
            time.sleep(wait)

# Example: create a branch with retry
branch = retry_on_conflict(
    lambda: w.postgres.create_branch(
        parent="projects/my-project",
        branch=Branch(spec=BranchSpec(no_expiry=True)),
        branch_id="my-branch",
    ).wait()
)
```

##### curl

```bash
# Retry with exponential backoff on 409 responses
retry_on_conflict() {
  local cmd=("$@")
  local max_attempts=5
  local delay=0.1
  local attempt=0

  while [ $attempt -lt $max_attempts ]; do
    response=$(curl -s -w "\n%{http_code}" "${cmd[@]}")
    http_code=$(echo "$response" | tail -n1)
    body=$(echo "$response" | sed '$d')

    if [ "$http_code" -ne 409 ]; then
      echo "$body"
      return 0
    fi

    attempt=$((attempt + 1))
    if [ $attempt -eq $max_attempts ]; then
      echo "Max retries reached. Last response: $body" >&2
      return 1
    fi

    echo "Conflicting operation in progress. Retrying in ${delay}s..." >&2
    sleep "$delay"
    delay=$((delay * 2))
  done
}

# Example: create a branch with retry
retry_on_conflict \
  -X POST "$WORKSPACE/api/2.0/postgres/projects/my-project/branches?branch_id=my-branch" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{"spec": {"no_expiry": true}}'
```

Note

A `409 Conflict` on a Lakebase API request means the request was not accepted, not that it was applied. Always verify the resource state after a successful retry by calling the corresponding `GET` endpoint.

## SDKs and infrastructure-as-code

- [Python SDK](https://databricks-sdk-py.readthedocs.io/en/latest/workspace/postgres/postgres.html)
- [Java SDK](https://javadoc.io/doc/com.databricks/databricks-sdk-java/latest/index.html)
- [Go SDK](https://pkg.go.dev/github.com/databricks/databricks-sdk-go@v0.96.0/service/postgres#PostgresInterface)
- [Declarative Automation Bundles](<../../23_Developers/bundles_ac2b9f.md>)
- [Manage Lakebase projects with Bundles](<../manage_with_bundles/_index.md>)
- [Terraform provider](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/postgres_project)
- [Get started with Terraform for Lakebase](<../automate_with_terraform/_index.md>)
