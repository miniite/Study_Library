---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/api_usage/02_Available_endpoints"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/api-usage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakebase API guide - Available endpoints

[← Authentication](<01_Authentication.md>) · [Common patterns →](<03_Common_patterns.md>) · section 2/3 of [Lakebase API guide](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Overview of the Lakebase API for managing projects programmatically using the REST API, Databricks CLI, and Databricks SDKs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/api-usage](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/api-usage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

All endpoints use the base path `/api/2.0/postgres/`.

### Projects

| Operation | Method | Endpoint | Documentation |
| --- | --- | --- | --- |
| Create project | `POST` | `/projects` | [Create a project](<../manage_projects.md#create-projects>) |
| Update project | `PATCH` | `/projects/{project_id}` | [General settings](<../manage_projects.md#general>) |
| Delete project | `DELETE` | `/projects/{project_id}` | [Delete a project](<../manage_projects.md#delete-projects>) |
| Get project | `GET` | `/projects/{project_id}` | [Get project details](<../manage_projects.md#get-project>) |
| List projects | `GET` | `/projects` | [List projects](<../manage_projects.md#list-projects>) |

### Branches

| Operation | Method | Endpoint | Documentation |
| --- | --- | --- | --- |
| Create branch | `POST` | `/projects/{project_id}/branches` | [Create a branch](<../manage_branches/_index.md>) |
| Update branch | `PATCH` | `/projects/{project_id}/branches/{branch_id}` | [Update branch settings](<../manage_branches/_index.md>) |
| Delete branch | `DELETE` | `/projects/{project_id}/branches/{branch_id}` | [Delete a branch](<../manage_branches/_index.md>) |
| Get branch | `GET` | `/projects/{project_id}/branches/{branch_id}` | [View branches](<../manage_branches/_index.md>) |
| List branches | `GET` | `/projects/{project_id}/branches` | [List branches](<../manage_branches/_index.md>) |

### Snapshots

| Operation | Method | Endpoint | Documentation |
| --- | --- | --- | --- |
| Create snapshot | `POST` | `/projects/{project_id}/snapshots` | [Create a snapshot](<../snapshots/_index.md>) |
| Delete snapshot | `DELETE` | `/projects/{project_id}/snapshots/{snapshot_id}` | [Delete a snapshot](<../snapshots/_index.md>) |
| Get snapshot | `GET` | `/projects/{project_id}/snapshots/{snapshot_id}` | [Get and list snapshots](<../snapshots/_index.md>) |
| List snapshots | `GET` | `/projects/{project_id}/snapshots` | [Get and list snapshots](<../snapshots/_index.md>) |
| Restore snapshot (create branch from snapshot) | `POST` | `/projects/{project_id}/branches` | [Restore from a snapshot](<../snapshots/_index.md>) |

### Endpoints (Computes and Read Replicas)

In the API, a compute is called an **endpoint**. For a conceptual overview, see [Computes and endpoints](<../computes_and_endpoints.md>).

The following table maps UI concepts to their API equivalents:

| UI concept | API resource or field | Documentation |
| --- | --- | --- |
| Primary compute | Endpoint with `endpoint_type: ENDPOINT_TYPE_READ_WRITE` | [Manage computes](<../manage_computes/_index.md>) |
| Read replica | Endpoint with `endpoint_type: ENDPOINT_TYPE_READ_ONLY` | [Manage read replicas](<../manage_read_replicas/_index.md>) |
| High availability | `group` field (`EndpointGroupSpec`) on endpoint spec | [Manage high availability](<../manage_high_availability/_index.md>) |
| Compute identifiers (UID, Resource name) | `uid` and `name` (full resource path) on the Endpoint object | [Compute identifiers](<../manage_computes/_index.md>) |

#### Available operations

| Operation | Method | Endpoint | Documentation |
| --- | --- | --- | --- |
| Create endpoint | `POST` | `/projects/{project_id}/branches/{branch_id}/endpoints` | [Create a read replica](<../manage_read_replicas/_index.md>) |
| Update endpoint | `PATCH` | `/projects/{project_id}/branches/{branch_id}/endpoints/{endpoint_id}` | [Edit a compute](<../manage_computes/_index.md>) / [Edit a read replica](<../manage_read_replicas/_index.md>) / [Manage high availability](<../manage_high_availability/_index.md>) |
| Delete endpoint | `DELETE` | `/projects/{project_id}/branches/{branch_id}/endpoints/{endpoint_id}` | [Delete a read replica](<../manage_read_replicas/_index.md>) |
| Get endpoint | `GET` | `/projects/{project_id}/branches/{branch_id}/endpoints/{endpoint_id}` | [View computes](<../manage_computes/_index.md>) |
| List endpoints | `GET` | `/projects/{project_id}/branches/{branch_id}/endpoints` | [View computes](<../manage_computes/_index.md>) |

### Roles

| Operation | Method | Endpoint | Documentation |
| --- | --- | --- | --- |
| List roles | `GET` | `/projects/{project_id}/branches/{branch_id}/roles` | [View Postgres roles](<../postgres_roles/_index.md>) |
| Create role | `POST` | `/projects/{project_id}/branches/{branch_id}/roles` | [Create an OAuth role](<../postgres_roles/_index.md>) | [Create a password role](<../postgres_roles/_index.md>) |
| Get role | `GET` | `/projects/{project_id}/branches/{branch_id}/roles/{role_id}` | [View Postgres roles](<../postgres_roles/_index.md>) |
| Update role | `PATCH` | `/projects/{project_id}/branches/{branch_id}/roles/{role_id}` | [Update a role](<../postgres_roles/_index.md>) |
| Delete role | `DELETE` | `/projects/{project_id}/branches/{branch_id}/roles/{role_id}` | [Delete a role](<../manage_roles/_index.md>) |

### Backup schedule

A root branch has a single backup schedule. Only get and update are available. Update replaces the schedule's full set of cadences. This API is in Beta and available to all Lakebase workspaces.

| Operation | Method | Endpoint | Documentation |
| --- | --- | --- | --- |
| Get backup schedule | `GET` | `/projects/{project_id}/branches/{branch_id}/snapshot-schedule` | [Create a backup schedule](<../snapshots/_index.md>) |
| Update backup schedule | `PATCH` | `/projects/{project_id}/branches/{branch_id}/snapshot-schedule` | [Create a backup schedule](<../snapshots/_index.md>) |

Note

Update is a long-running operation. Poll the returned operation until `done: true`. See [Long-running operations](#long-running-operations).

### Catalogs

| Operation | Method | Endpoint | Documentation |
| --- | --- | --- | --- |
| Register database with Unity Catalog | `POST` | `/catalogs` | [Register a database](<../register_uc/02_Register_a_database.md#register-a-database>) |
| Get catalog registration | `GET` | `/catalogs/{catalog_id}` | [Check registration status](<../register_uc/03_Explore_registered_databases.md#check-registration-status>) |
| Delete catalog registration | `DELETE` | `/catalogs/{catalog_id}` | [Unregister a database](<../register_uc/04_Unregister_a_database.md#unregister-a-database>) |

Note

Register and delete are long-running operations. Poll the returned operation until `done: true`. See [Long-running operations](#long-running-operations).

Deleting a catalog registration does not drop the underlying Postgres database.

### Synced Tables

| Operation | Method | Endpoint | Documentation |
| --- | --- | --- | --- |
| Create synced table | `POST` | `/synced_tables` | [Create a synced table](<../sync_tables/02_Create_a_synced_table.md#create-a-synced-table>) |
| Get synced table | `GET` | `/synced_tables/{table_name}` | [Check sync status](<../sync_tables/04_Check_sync_status.md#check-sync-status>) |
| Delete synced table | `DELETE` | `/synced_tables/{table_name}` | [Delete a synced table](<../sync_tables/08_Delete_a_synced_table.md#delete-a-synced-table>) |

Note

The `table_name` in the path uses the format `catalog.schema.table`.

Create and delete are long-running operations. Poll the returned operation until `done: true`. See [Long-running operations](#long-running-operations).

Deleting a synced table removes the Unity Catalog registration only. Drop the Postgres table separately to free up space.

### Change Data Feed

[Lakebase Change Data Feed](<../lakebase_cdf/_index.md>) (CDF) operations are scoped to a branch. For request and response details, see the CDF operations in the [Postgres API reference](https://docs.databricks.com/api/postgres/v1/postgres).

| Operation | Method | Documentation |
| --- | --- | --- |
| Create CDF configuration | `POST` | [Start the change data feed](<../lakebase_cdf/04_Set_up_Lakebase_CDF.md#step-2-start-the-change-data-feed>) |
| Get CDF status | `GET` | [Start the change data feed](<../lakebase_cdf/04_Set_up_Lakebase_CDF.md#step-2-start-the-change-data-feed>) |
| List CDF statuses | `GET` | [Start the change data feed](<../lakebase_cdf/04_Set_up_Lakebase_CDF.md#step-2-start-the-change-data-feed>) |
| Get CDF configuration | `GET` | [Start the change data feed](<../lakebase_cdf/04_Set_up_Lakebase_CDF.md#step-2-start-the-change-data-feed>) |
| Delete CDF configuration | `DELETE` | [Disable Lakebase CDF](<../lakebase_cdf/08_Data_type_mapping.md#disable-lakebase-cdf>) |

Note

Create a CDF configuration to start a change data feed. You can also start a feed from the Lakebase UI. See [Start the change data feed](<../lakebase_cdf/04_Set_up_Lakebase_CDF.md#step-2-start-the-change-data-feed>).

Deleting a CDF configuration permanently removes the configuration and its table mappings; the destination Delta tables in Unity Catalog are preserved.

### Database Credentials

| Operation | Method | Endpoint | Documentation |
| --- | --- | --- | --- |
| Generate database credential | `POST` | `/credentials` | [OAuth token authentication](<../authentication/_index.md>) |

### Operations

| Operation | Method | Endpoint | Documentation |
| --- | --- | --- | --- |
| Get operation | `GET` | `/projects/{project_id}/operations/{operation_id}` | [See example below](#get-operation-example) |

### Permissions

Project ACL permissions use the [standard Azure Databricks Permissions API](https://docs.databricks.com/api/workspace/permissions), not the `/api/2.0/postgres/` base path. Set the `request_object_type` to `database-projects` and `request_object_id` to your project ID (for example, `my-app`).

| Operation | Method | Endpoint | Documentation |
| --- | --- | --- | --- |
| Get project permissions | `GET` | `/api/2.0/permissions/database-projects/{project_id}` | [Permissions API reference](https://docs.databricks.com/api/workspace/permissions/get) |
| Update project permissions | `PATCH` | `/api/2.0/permissions/database-projects/{project_id}` | [Permissions API reference](https://docs.databricks.com/api/workspace/permissions/update) |
| Replace project permissions | `PUT` | `/api/2.0/permissions/database-projects/{project_id}` | [Permissions API reference](https://docs.databricks.com/api/workspace/permissions/set) |

The grantable permission levels for Lakebase projects are `CAN_USE` and `CAN_MANAGE`. `CAN_CREATE` is an inherited level and cannot be set via the API. See [Permission levels](<../grant_permissions_programmatically.md#permission-levels>).

For usage examples and CLI/SDK/Terraform equivalents, see [Grant permissions programmatically](<../grant_permissions_programmatically.md>).

### Get operation

Check the status of a long-running operation by its resource name.

#### Python SDK

```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.service.postgres import Project, ProjectSpec

w = WorkspaceClient()

# Start an operation (example: create project)
operation = w.postgres.create_project(
    project=Project(spec=ProjectSpec(pg_version=17)),
    project_id="my-project",
)
print(f"Operation started: {operation.name()}")

# Wait for completion
result = operation.wait()
print(f"Operation completed: {result.name}")
```

#### Java SDK

```java
import com.databricks.sdk.WorkspaceClient;
import com.databricks.sdk.service.postgres.*;

WorkspaceClient w = new WorkspaceClient();

// Start an operation (example: create project)
CreateProjectOperation operation = w.postgres().createProject(
    new CreateProjectRequest()
        .setProjectId("my-project")
        .setProject(new Project()
            .setSpec(new ProjectSpec()
                .setPgVersion(17L)))
);
System.out.println("Operation started: " + operation.getName());

// Wait for completion
Project result = operation.waitForCompletion();
System.out.println("Operation completed: " + result.getName());
```

#### CLI

The CLI automatically waits for operations to complete by default. Use `--no-wait` to skip polling:

```bash
# Create project without waiting
databricks postgres create-project my-project --no-wait \
  --json '{"spec": {"pg_version": 17}}'

# Later, check the operation status using the operation name from the response
databricks postgres get-operation projects/my-project/operations/<operation-id>
```

#### curl

```bash
# Get operation status
curl -X GET "$WORKSPACE/api/2.0/postgres/projects/my-project/operations/<operation-id>" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" | jq
```

**Response format:**

```json
{
  "name": "projects/my-project/operations/<operation-id>",
  "done": true,
  "response": {
    "@type": "type.googleapis.com/databricks.postgres.v1.Project",
    "name": "projects/my-project",
    ...
  }
}
```

**Fields:**

- `done`: `false` while in progress, `true` when complete
- `response`: Contains the result when `done` is `true`
- `error`: Contains error details if operation failed
