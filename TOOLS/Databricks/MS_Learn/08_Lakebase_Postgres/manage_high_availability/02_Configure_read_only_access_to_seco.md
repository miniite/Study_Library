---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/manage_high_availability/02_Configure_read_only_access_to_seco"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-high-availability"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage high availability - Configure read-only access to secondary compute instances

[← Enable high availability](<01_Enable_high_availability.md>) · [Change the number of secondary compute instances →](<03_Change_the_number_of_secondary_com.md>) · section 2/4 of [Manage high availability](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Enable and configure high availability, manage read-only access to secondary compute instances, and obtain connection strings for Lakebase endpoints.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-high-availability](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-high-availability); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Allow access to read-only compute instances** controls whether secondary compute instances serve read traffic via the `-ro` connection string.

### UI

1. On the **Computes** tab, click **Edit** on the primary compute.
2. Under **High availability**, check or uncheck **Allow access to read-only compute instances**.
3. Click **Save**.

### Python SDK

```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.service.postgres import (
    Endpoint, EndpointSpec, EndpointType, EndpointGroupSpec, FieldMask
)

w = WorkspaceClient()

endpoint_name = "projects/my-project/branches/production/endpoints/my-endpoint"

# Get current group size first
current = w.postgres.get_endpoint(name=endpoint_name)
current_size = current.status.group.max

w.postgres.update_endpoint(
    name=endpoint_name,
    endpoint=Endpoint(
        name=endpoint_name,
        spec=EndpointSpec(
            endpoint_type=EndpointType.ENDPOINT_TYPE_READ_WRITE,
            group=EndpointGroupSpec(
                min=current_size,
                max=current_size,
                enable_readable_secondaries=True  # set False to disable
            )
        )
    ),
    update_mask=FieldMask(field_mask=["spec.group.enable_readable_secondaries"])
).wait()
```

### CLI

```bash
# Replace 2 with your current group size
databricks postgres update-endpoint \
  projects/my-project/branches/production/endpoints/my-endpoint \
  "spec.group.enable_readable_secondaries" \
  --json '{
    "spec": {
      "group": {
        "min": 2,
        "max": 2,
        "enable_readable_secondaries": true
      }
    }
  }'
```

### curl

```bash
# Replace 2 with your current group size
curl -X PATCH "$DATABRICKS_HOST/api/2.0/postgres/projects/my-project/branches/production/endpoints/my-endpoint?update_mask=spec.group.enable_readable_secondaries" \
  -H "Authorization: Bearer $DATABRICKS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "projects/my-project/branches/production/endpoints/my-endpoint",
    "spec": {
      "group": {
        "min": 2,
        "max": 2,
        "enable_readable_secondaries": true
      }
    }
  }' | jq
```

Warning

With only **one** secondary compute instance and read access enabled, all read traffic on the `-ro` connection string is interrupted during a failover until a replacement is added. For resilient read access, configure **two or more** secondary compute instances with read access enabled.
