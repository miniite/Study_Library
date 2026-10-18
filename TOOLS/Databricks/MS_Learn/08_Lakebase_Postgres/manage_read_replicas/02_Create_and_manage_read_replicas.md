---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/manage_read_replicas/02_Create_and_manage_read_replicas"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-read-replicas"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage read replicas - Create and manage read replicas

[← Understanding read replicas](<01_Understanding_read_replicas.md>) · [Additional resources →](<03_Additional_resources.md>) · section 2/3 of [Manage read replicas](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to create and manage read replicas in Lakebase Postgres projects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-read-replicas](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-read-replicas); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Limits

- Maximum of **6 read replicas per branch**.
- Read replicas count toward the project-wide limit of **20 concurrently active compute instances**. See [Project limits](<../manage_projects.md#limits>).

### Prerequisites

- A Lakebase project. See [Create a project](<../manage_projects.md#create-projects>).

### Create a read replica

To create a read replica:

#### UI

1. In the Lakebase App, navigate to your project, branch, and the **Computes** tab.
2. Click **Add Read Replica**.
3. Enter a name for your read replica, configure the compute settings (autoscaling range and scale-to-zero behavior), and click **Add**.



#### Python SDK

```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.service.postgres import Endpoint, EndpointSpec, EndpointType

w = WorkspaceClient()

# Create read replica endpoint (READ_ONLY)
endpoint_spec = EndpointSpec(
    endpoint_type=EndpointType.ENDPOINT_TYPE_READ_ONLY,
    autoscaling_limit_max_cu=2.0
)

endpoint = Endpoint(spec=endpoint_spec)

result = w.postgres.create_endpoint(
    parent="projects/my-project/branches/production",
    endpoint=endpoint,
    endpoint_id="my-read-replica"
).wait()

print(f"Endpoint created: {result.name}")
print(f"Host: {result.status.hosts.host}")
```

#### Java SDK

```java
import com.databricks.sdk.WorkspaceClient;
import com.databricks.sdk.service.postgres.*;

WorkspaceClient w = new WorkspaceClient();

// Create read replica endpoint (READ_ONLY)
EndpointSpec endpointSpec = new EndpointSpec()
    .setEndpointType(EndpointType.ENDPOINT_TYPE_READ_ONLY)
    .setAutoscalingLimitMaxCu(2.0);

Endpoint endpoint = new Endpoint()
    .setSpec(endpointSpec);

Endpoint result = w.postgres().createEndpoint(
    new CreateEndpointRequest()
        .setParent("projects/my-project/branches/production")
        .setEndpoint(endpoint)
        .setEndpointId("my-read-replica")
).waitForCompletion();

System.out.println("Endpoint created: " + result.getName());
System.out.println("Host: " + result.getStatus().getHosts().getHost());
```

#### CLI

```bash
# Create a read replica for a branch
databricks postgres create-endpoint projects/my-project/branches/production my-read-replica \
  --json '{
    "spec": {
      "endpoint_type": "ENDPOINT_TYPE_READ_ONLY",
      "autoscaling_limit_min_cu": 0.5,
      "autoscaling_limit_max_cu": 4.0
    }
  }'
```

#### curl

```bash
curl -X POST "$WORKSPACE/api/2.0/postgres/projects/my-project/branches/production/endpoints?endpoint_id=my-read-replica" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "spec": {
      "endpoint_type": "ENDPOINT_TYPE_READ_ONLY",
      "autoscaling_limit_min_cu": 0.5,
      "autoscaling_limit_max_cu": 4.0
    }
  }' | jq
```

Note

The compute size configuration determines the processing power of your database. Learn more: [Manage computes](<../manage_computes/_index.md>)

Your read replica is provisioned in a few seconds and appears on the **Computes** tab for the branch.

### View read replicas

To view read replicas for a branch, navigate to your project in the Lakebase App, select a branch from the **Branches** page, and view the **Computes** tab where all read replica computes are listed.

### Connect to a read replica

Connecting to a read replica follows the same process as connecting to your primary read-write compute, except you select a read replica compute when obtaining your connection information.

To get connection information for a read replica:

1. In the Lakebase App, click **Connect** on your project dashboard.
2. Select the branch, database, role, and the read replica compute from the **Compute** dropdown, then copy the provided connection string.

You can connect using either an OAuth Postgres role, just as you would with your primary read-write compute.

Important

Write operations are not permitted on read replica connections. Attempting to execute write operations will result in an error.

For complete information about authentication methods and connection options, see [Connect to your project](<../connect.md>).

### Edit a read replica

You can edit a read replica to change the compute size or scale-to-zero configuration.

To edit a read replica:

#### UI

1. Navigate to your branch's **Computes** tab in the Lakebase App.
2. Find the read replica, click **Edit**, update the compute settings, and click **Save**.

#### Python SDK

```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.service.postgres import Endpoint, EndpointSpec, EndpointType, FieldMask

w = WorkspaceClient()

# Update read replica size
endpoint_name = "projects/my-project/branches/production/endpoints/my-read-replica"

endpoint_spec = EndpointSpec(
    endpoint_type=EndpointType.ENDPOINT_TYPE_READ_ONLY,
    autoscaling_limit_min_cu=1.0,
    autoscaling_limit_max_cu=8.0
)
endpoint = Endpoint(name=endpoint_name, spec=endpoint_spec)
update_mask = FieldMask(field_mask=[
    "spec.autoscaling_limit_min_cu",
    "spec.autoscaling_limit_max_cu"
])

result = w.postgres.update_endpoint(
    name=endpoint_name,
    endpoint=endpoint,
    update_mask=update_mask
).wait()

print(f"Updated read replica size: {result.status.autoscaling_limit_min_cu}-{result.status.autoscaling_limit_max_cu} CU")
```

#### Java SDK

```java
import com.databricks.sdk.WorkspaceClient;
import com.databricks.sdk.service.postgres.*;
import com.google.protobuf.FieldMask;

WorkspaceClient w = new WorkspaceClient();

// Update read replica size
String endpointName = "projects/my-project/branches/production/endpoints/my-read-replica";

EndpointSpec endpointSpec = new EndpointSpec()
    .setAutoscalingLimitMinCu(1.0)
    .setAutoscalingLimitMaxCu(8.0);

FieldMask updateMask = FieldMask.newBuilder()
    .addPaths("spec.autoscaling_limit_min_cu")
    .addPaths("spec.autoscaling_limit_max_cu")
    .build();

w.postgres().updateEndpoint(
    new UpdateEndpointRequest()
        .setName(endpointName)
        .setEndpoint(new Endpoint().setSpec(endpointSpec))
        .setUpdateMask(updateMask)
);

System.out.println("Update initiated");
```

#### CLI

```bash
# Update a read replica's autoscaling settings
databricks postgres update-endpoint projects/my-project/branches/production/endpoints/my-read-replica "spec.autoscaling_limit_min_cu,spec.autoscaling_limit_max_cu" \
  --json '{
    "spec": {
      "autoscaling_limit_min_cu": 1.0,
      "autoscaling_limit_max_cu": 8.0
    }
  }'
```

#### curl

```bash
# Update a read replica's autoscaling settings
curl -X PATCH "$WORKSPACE/api/2.0/postgres/projects/my-project/branches/production/endpoints/my-read-replica?update_mask=spec.autoscaling_limit_min_cu,spec.autoscaling_limit_max_cu" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "projects/my-project/branches/production/endpoints/my-read-replica",
    "spec": {
      "autoscaling_limit_min_cu": 1.0,
      "autoscaling_limit_max_cu": 8.0
    }
  }' | jq
```

Learn more: [Manage computes](<../manage_computes/_index.md>)

### Delete a read replica

Deleting a read replica is a permanent action. However, you can quickly create a new read replica if you need one.

To delete a read replica:

#### UI

1. Navigate to your branch's **Computes** tab in the Lakebase App.
2. Find the read replica, click **Edit**, **Delete**, and confirm the deletion.

#### Python SDK

```python
from databricks.sdk import WorkspaceClient

w = WorkspaceClient()

# Delete endpoint
w.postgres.delete_endpoint(
    name="projects/my-project/branches/production/endpoints/my-read-replica"
).wait()

print("Endpoint deleted")
```

The delete operation is asynchronous. The `.wait()` method blocks until the deletion is complete.

#### Java SDK

```java
import com.databricks.sdk.WorkspaceClient;

WorkspaceClient w = new WorkspaceClient();

// Delete endpoint
w.postgres().deleteEndpoint(
    "projects/my-project/branches/production/endpoints/my-read-replica"
);

System.out.println("Delete initiated");
```

#### CLI

```bash
# Delete a read replica
databricks postgres delete-endpoint projects/my-project/branches/production/endpoints/my-read-replica
```

#### curl

```bash
curl -X DELETE "$WORKSPACE/api/2.0/postgres/projects/my-project/branches/production/endpoints/my-read-replica" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" | jq
```

**Response:**

```json
{
  "name": "projects/my-project/branches/production/endpoints/my-read-replica/operations/...",
  "done": true,
  "response": {
    "@type": "type.googleapis.com/google.protobuf.Empty"
  }
}
```

### Troubleshoot replication delay

If your read replicas are falling behind, follow these steps to diagnose and resolve the issue:

#### Verify configuration alignment

If replication lag is detected, ensure that the configurations for the primary and read replica computes are aligned. Specifically, confirm that the following parameters match between your primary compute and read replica compute:

- `max_connections`
- `max_prepared_transactions`
- `max_locks_per_transaction`
- `max_wal_senders`
- `max_worker_processes`

You can run the following query on both your primary read-write compute and read replica compute using the Lakebase SQL editor or a SQL client like `psql`:

```sql
SELECT name, setting
FROM pg_settings
WHERE name IN (
  'max_connections',
  'max_prepared_transactions',
  'max_locks_per_transaction',
  'max_wal_senders',
  'max_worker_processes'
);
```

Compare the results from both computes to identify any misaligned settings.

#### Restart read replica computes

If the configurations are not aligned, restart your read replica computes to automatically update their settings. Navigate to your branch's **Computes** tab, find the read replica, and click **Edit**, then **Restart**.

Note

When increasing the size of your primary read-write compute, always restart associated read replicas to ensure their configurations remain aligned.
