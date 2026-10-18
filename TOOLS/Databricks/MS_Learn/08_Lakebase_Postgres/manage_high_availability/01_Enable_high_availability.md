---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/manage_high_availability/01_Enable_high_availability"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-high-availability"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage high availability - Enable high availability

[← overview](<_index.md>) · [Configure read-only access to secondary compute instances →](<02_Configure_read_only_access_to_seco.md>) · section 1/4 of [Manage high availability](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Enable and configure high availability, manage read-only access to secondary compute instances, and obtain connection strings for Lakebase endpoints.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-high-availability](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-high-availability); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To enable high availability, set the compute type and HA configuration in the UI or configure the endpoint's `EndpointGroupSpec` via the API.

### Prerequisites

- Scale to zero must be disabled. In the UI, set **Scale to zero** to **Off** in the edit compute drawer. Via the API, set `no_suspension: true` in the endpoint spec (use `spec.suspension` as the update mask).

#### UI

After creating a project, click the primary compute link from the project dashboard to open the edit compute drawer.

![Project dashboard showing the production branch with its primary compute link](<../../_media/ha_project_dashboard_34ecc1_5fdbac.png>)

Set **Compute type** to **High availability**, then choose a **Configuration** under **High availability**:

- **2** (1 primary, 1 secondary),
- **3** (1 primary, 2 secondaries),
- or **4** (1 primary, 3 secondaries) total compute instances.

![Edit compute drawer showing the Compute type toggle set to High availability and the Configuration dropdown with options for 2, 3, or 4 total compute instances](<../../_media/ha_edit_primary_compute_7b079a_e67480.png>)

Lakebase provisions secondary compute instances in different availability zones. Once all compute instances are active, the endpoint has automatic failover.

#### Python SDK

```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.service.postgres import (
    Endpoint, EndpointSpec, EndpointType, EndpointGroupSpec, FieldMask
)

w = WorkspaceClient()

endpoint_name = "projects/my-project/branches/production/endpoints/my-endpoint"

result = w.postgres.update_endpoint(
    name=endpoint_name,
    endpoint=Endpoint(
        name=endpoint_name,
        spec=EndpointSpec(
            endpoint_type=EndpointType.ENDPOINT_TYPE_READ_WRITE,
            no_suspension=True,
            group=EndpointGroupSpec(
                min=2,
                max=2,
                enable_readable_secondaries=True
            )
        )
    ),
    update_mask=FieldMask(field_mask=["spec.group", "spec.suspension"])
).wait()

print(f"Group size: {result.status.group.max}")
print(f"Host: {result.status.hosts.host}")
print(f"Read-only host: {result.status.hosts.read_only_host}")
```

#### CLI

```bash
databricks postgres update-endpoint \
  projects/my-project/branches/production/endpoints/my-endpoint \
  "spec.group,spec.suspension" \
  --json '{
    "spec": {
      "no_suspension": true,
      "group": {
        "min": 2,
        "max": 2,
        "enable_readable_secondaries": true
      }
    }
  }'
```

#### curl

```bash
curl -X PATCH "$DATABRICKS_HOST/api/2.0/postgres/projects/my-project/branches/production/endpoints/my-endpoint?update_mask=spec.group,spec.suspension" \
  -H "Authorization: Bearer $DATABRICKS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "projects/my-project/branches/production/endpoints/my-endpoint",
    "spec": {
      "no_suspension": true,
      "group": {
        "min": 2,
        "max": 2,
        "enable_readable_secondaries": true
      }
    }
  }' | jq
```
