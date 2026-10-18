---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/manage_high_availability/03_Change_the_number_of_secondary_com"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-high-availability"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage high availability - Change the number of secondary compute instances

[← Configure read-only access to secondary compute instances](<02_Configure_read_only_access_to_seco.md>) · [Obtain connection strings →](<04_Obtain_connection_strings.md>) · section 3/4 of [Manage high availability](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Enable and configure high availability, manage read-only access to secondary compute instances, and obtain connection strings for Lakebase endpoints.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-high-availability](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-high-availability); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### UI

1. On the **Computes** tab, click **Edit** on the primary compute.
2. Under **High availability**, choose a new **Compute configuration** from the dropdown (**2**, **3**, or **4** total compute instances).
3. Click **Save**.

Note

To disable high availability, set **Compute type** back to **Single compute**. This removes all secondary compute instances and your endpoint returns to a single-compute configuration.

### Python SDK

```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.service.postgres import (
    Endpoint, EndpointSpec, EndpointType, EndpointGroupSpec, FieldMask
)

w = WorkspaceClient()

endpoint_name = "projects/my-project/branches/production/endpoints/my-endpoint"

# Scale to 3 compute instances (1 primary + 2 secondaries)
w.postgres.update_endpoint(
    name=endpoint_name,
    endpoint=Endpoint(
        name=endpoint_name,
        spec=EndpointSpec(
            endpoint_type=EndpointType.ENDPOINT_TYPE_READ_WRITE,
            group=EndpointGroupSpec(min=3, max=3)
        )
    ),
    update_mask=FieldMask(field_mask=["spec.group.min", "spec.group.max"])
).wait()
```

### CLI

```bash
# Scale to 3 compute instances (1 primary + 2 secondaries)
databricks postgres update-endpoint \
  projects/my-project/branches/production/endpoints/my-endpoint \
  "spec.group.min,spec.group.max" \
  --json '{
    "spec": {
      "group": { "min": 3, "max": 3 }
    }
  }'
```

### curl

```bash
curl -X PATCH "$DATABRICKS_HOST/api/2.0/postgres/projects/my-project/branches/production/endpoints/my-endpoint?update_mask=spec.group.min,spec.group.max" \
  -H "Authorization: Bearer $DATABRICKS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "projects/my-project/branches/production/endpoints/my-endpoint",
    "spec": {
      "group": { "min": 3, "max": 3 }
    }
  }' | jq
```

## View high availability status and roles

The **Computes** tab shows every compute instance in your high availability configuration with its current role, status, and access level.

![Computes tab showing one Primary compute instance with Read/Write access and three secondary compute instances with Read-only access, all ACTIVE](<../../_media/ha_computes_tab_9cfb86_d6dfe9.png>)

| Column | Values |
| --- | --- |
| **Role** | Primary, Secondary |
| **Status** | Starting, Active |
| **Access** | Read/Write (primary), Read-only (secondary compute instance with access enabled), Disabled (secondary compute instance without read access) |

The primary compute header also shows the endpoint ID, autoscaling range, and secondary count (e.g. `8 ↔ 16 CU · 3 secondaries`).
