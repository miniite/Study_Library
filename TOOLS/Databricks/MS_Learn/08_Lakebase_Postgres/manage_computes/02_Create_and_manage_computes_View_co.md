---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/manage_computes/02_Create_and_manage_computes_View_co"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-computes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage computes - Create and manage computes - View computes

[← Understanding computes](<01_Understanding_computes.md>) · [Create and manage computes - Edit a compute →](<03_Create_and_manage_computes_Edit_a.md>) · section 2/7 of [Manage computes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Configure and manage compute resources for Lakebase Postgres projects including sizing, scaling, and performance optimization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-computes](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-computes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

#### View in UI

To view the computes for a branch, navigate to your project's **Branches** page in the Lakebase App and select a branch to view its **Computes** tab.

![Computes tab showing compute information](<../../_media/view_computes_11e471_d23393.png>)

The Computes tab displays information about all computes associated with the branch. The information shown on the Computes tab is outlined in the following table.

| Detail | Description |
| --- | --- |
| **Compute type** | The compute type is either Primary (read-write) or [Read Replica](<../read_replicas.md>) (read only). A branch can have a single Primary (read-write) and multiple Read Replica (read only) computes. |
| **Status** | Current status: Active or Suspended (when the compute has been suspended due to [scale to zero](<../scale_to_zero.md>)). Shows the date and time the compute was suspended. |
| **UID** | The system-generated unique identifier for the compute, which starts with an `ep-` prefix. This value appears in the connection hostname. See [Compute identifiers](<_index.md>). |
| **Size** | The compute size in [compute units (CU)](<_index.md>). Shows a single CU value (for example, 8 CU) for fixed-size computes. Shows a range (for example, 8-16) for computes with autoscaling enabled. |
| **Last active** | The date and time when the compute was last active. |

For each compute, you can:

- Click **Connect** to open a connection dialog with connection details for the branch associated with the compute. The dialog includes a **Connection pooling** toggle for native Postgres password roles. See [Connect to your database](<../connect_overview.md>) and [Use connection pooling](<../connection_pooling.md>).
- Click **Edit** to modify the compute size (fixed or autoscaling range) and configure scale-to-zero settings. See [Edit a compute](<_index.md>).
- Click the menu icon to access additional options:
  - **Monitor activity**: View compute activity and performance metrics. See [Monitor your database](<../monitor.md>).
  - **Restart compute**: Restart the compute to resolve connection issues or apply configuration changes. See [Restart a compute](<_index.md>).

To add a read replica compute to the branch, click **Add Read Replica**. Read replicas are read-only computes that enable horizontal scaling by letting you offload read workload from your primary compute. See [Read replicas](<../read_replicas.md>) and [Manage read replicas](<../manage_read_replicas/_index.md>).

#### Get a compute programmatically

To get details about a specific compute using the Postgres API:

##### Python SDK

```python
from databricks.sdk import WorkspaceClient

w = WorkspaceClient()

# Get endpoint details
endpoint = w.postgres.get_endpoint(
    name="projects/my-project/branches/production/endpoints/my-compute"
)

print(f"Endpoint: {endpoint.name}")
print(f"Type: {endpoint.status.endpoint_type}")
print(f"State: {endpoint.status.current_state}")
print(f"Host: {endpoint.status.hosts.host}")
print(f"Min CU: {endpoint.status.autoscaling_limit_min_cu}")
print(f"Max CU: {endpoint.status.autoscaling_limit_max_cu}")
```

In the SDK, access the host via `endpoint.status.hosts.host` (not `endpoint.status.host`).

##### Java SDK

```java
import com.databricks.sdk.WorkspaceClient;
import com.databricks.sdk.service.postgres.Endpoint;

WorkspaceClient w = new WorkspaceClient();

// Get endpoint details
Endpoint endpoint = w.postgres().getEndpoint(
    "projects/my-project/branches/production/endpoints/my-compute"
);

System.out.println("Endpoint: " + endpoint.getName());
System.out.println("Type: " + endpoint.getStatus().getEndpointType());
System.out.println("State: " + endpoint.getStatus().getCurrentState());
System.out.println("Host: " + endpoint.getStatus().getHosts().getHost());
System.out.println("Min CU: " + endpoint.getStatus().getAutoscalingLimitMinCu());
System.out.println("Max CU: " + endpoint.getStatus().getAutoscalingLimitMaxCu());
```

##### CLI

```bash
# Get endpoint details
databricks postgres get-endpoint projects/my-project/branches/production/endpoints/my-compute --output json | jq
```

##### curl

```bash
curl "$WORKSPACE/api/2.0/postgres/projects/my-project/branches/production/endpoints/my-compute" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" | jq
```

#### List computes programmatically

To list all computes and read replicas for a branch using the Postgres API:

##### Python SDK

```python
from databricks.sdk import WorkspaceClient

w = WorkspaceClient()

# List all endpoints for a branch
endpoints = list(w.postgres.list_endpoints(
    parent="projects/my-project/branches/production"
))

for endpoint in endpoints:
    print(f"Endpoint: {endpoint.name}")
    print(f"  Type: {endpoint.status.endpoint_type}")
    print(f"  State: {endpoint.status.current_state}")
    print(f"  Host: {endpoint.status.hosts.host}")
    print(f"  CU Range: {endpoint.status.autoscaling_limit_min_cu}-{endpoint.status.autoscaling_limit_max_cu}")
    print()
```

In the SDK, access the host via `endpoint.status.hosts.host` (not `endpoint.status.host`).

##### Java SDK

```java
import com.databricks.sdk.WorkspaceClient;
import com.databricks.sdk.service.postgres.*;

WorkspaceClient w = new WorkspaceClient();

// List all endpoints for a branch
for (Endpoint endpoint : w.postgres().listEndpoints("projects/my-project/branches/production")) {
    System.out.println("Endpoint: " + endpoint.getName());
    System.out.println("  Type: " + endpoint.getStatus().getEndpointType());
    System.out.println("  State: " + endpoint.getStatus().getCurrentState());
    System.out.println("  Host: " + endpoint.getStatus().getHosts().getHost());
    System.out.println("  CU Range: " + endpoint.getStatus().getAutoscalingLimitMinCu() +
        "-" + endpoint.getStatus().getAutoscalingLimitMaxCu());
    System.out.println();
}
```

##### CLI

```bash
# List endpoints for a branch
databricks postgres list-endpoints projects/my-project/branches/production --output json | jq
```

##### curl

```bash
curl "$WORKSPACE/api/2.0/postgres/projects/my-project/branches/production/endpoints" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" | jq
```

Note

**Typical branch configurations:**

- 1 endpoint: Primary read-write compute only
- 2+ endpoints: Primary compute plus one or more read replicas
