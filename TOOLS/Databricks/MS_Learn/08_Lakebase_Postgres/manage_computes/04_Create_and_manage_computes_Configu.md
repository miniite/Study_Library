---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/manage_computes/04_Create_and_manage_computes_Configu"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-computes"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage computes - Create and manage computes - Configure scale to zero

[← Create and manage computes - Edit a compute](<03_Create_and_manage_computes_Edit_a.md>) · [Create and manage computes - Disable or enable a compute →](<05_Create_and_manage_computes_Disable.md>) · section 4/7 of [Manage computes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Configure and manage compute resources for Lakebase Postgres projects including sizing, scaling, and performance optimization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-computes](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-computes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To configure scale to zero, include `spec.suspension` in the update mask. Set `suspend_timeout_duration` (60s–604800s) to define the inactivity timeout, or `no_suspension: true` to disable it. Don't set both. Setting `no_suspension: false` is invalid and returns an error. By default, the `production` branch has scale to zero enabled with a 24-hour timeout.

Scale to zero is available only for computes of 32 CU or smaller (for an autoscaling compute, the maximum size must be 32 CU or smaller). Setting a suspend timeout on a larger compute returns an error.

#### UI

1. Go to your branch's **Computes** tab in the Lakebase App.
2. Click **Edit** for the compute, then enable or disable the scale-to-zero setting. When enabled, configure the inactivity timeout between 60 seconds and 7 days.
3. Click **Save**.

![Scale to zero configuration](<../../_media/scale_to_zero_config_72bb32_8da94c.png>)

#### Python SDK

```python
from databricks.sdk import WorkspaceClient
from databricks.sdk.service.postgres import Endpoint, EndpointSpec, EndpointType, FieldMask
from google.protobuf.duration_pb2 import Duration

w = WorkspaceClient()
endpoint_name = "projects/my-project/branches/production/endpoints/my-compute"

# Disable scale to zero (compute stays active indefinitely)
endpoint_spec = EndpointSpec(
    endpoint_type=EndpointType.ENDPOINT_TYPE_READ_WRITE,
    no_suspension=True
)
w.postgres.update_endpoint(
    name=endpoint_name,
    endpoint=Endpoint(name=endpoint_name, spec=endpoint_spec),
    update_mask=FieldMask(field_mask=["spec.suspension"])
).wait()

# Enable scale to zero with a 5-minute inactivity timeout (60s–604800s)
endpoint_spec = EndpointSpec(
    endpoint_type=EndpointType.ENDPOINT_TYPE_READ_WRITE,
    suspend_timeout_duration=Duration(seconds=300)
)
w.postgres.update_endpoint(
    name=endpoint_name,
    endpoint=Endpoint(name=endpoint_name, spec=endpoint_spec),
    update_mask=FieldMask(field_mask=["spec.suspension"])
).wait()
```

#### Java SDK

```java
import com.databricks.sdk.WorkspaceClient;
import com.databricks.sdk.service.postgres.*;
import com.google.protobuf.Duration;
import com.google.protobuf.FieldMask;

WorkspaceClient w = new WorkspaceClient();
String endpointName = "projects/my-project/branches/production/endpoints/my-compute";

FieldMask updateMask = FieldMask.newBuilder()
    .addPaths("spec.suspension")
    .build();

// Disable scale to zero (compute stays active indefinitely)
EndpointSpec noSuspensionSpec = new EndpointSpec()
    .setNoSuspension(true);
w.postgres().updateEndpoint(
    new UpdateEndpointRequest()
        .setName(endpointName)
        .setEndpoint(new Endpoint().setSpec(noSuspensionSpec))
        .setUpdateMask(updateMask)
);

// Enable scale to zero with a 5-minute inactivity timeout (60s–604800s)
EndpointSpec timeoutSpec = new EndpointSpec()
    .setSuspendTimeoutDuration(
        Duration.newBuilder().setSeconds(300).build()
    );
w.postgres().updateEndpoint(
    new UpdateEndpointRequest()
        .setName(endpointName)
        .setEndpoint(new Endpoint().setSpec(timeoutSpec))
        .setUpdateMask(updateMask)
);
```

#### CLI

```bash
# Disable scale to zero (compute stays active indefinitely)
databricks postgres update-endpoint \
  projects/my-project/branches/production/endpoints/my-compute \
  spec.suspension \
  --json '{
    "spec": {
      "no_suspension": true
    }
  }'

# Enable scale to zero with a 5-minute inactivity timeout (60s–604800s)
databricks postgres update-endpoint \
  projects/my-project/branches/production/endpoints/my-compute \
  spec.suspension \
  --json '{
    "spec": {
      "suspend_timeout_duration": "300s"
    }
  }'
```

#### curl

```bash
# Disable scale to zero (compute stays active indefinitely)
curl -X PATCH "$WORKSPACE/api/2.0/postgres/projects/my-project/branches/production/endpoints/my-compute?update_mask=spec.suspension" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "projects/my-project/branches/production/endpoints/my-compute",
    "spec": {
      "no_suspension": true
    }
  }' | jq

# Enable scale to zero with a 5-minute inactivity timeout (60s–604800s)
curl -X PATCH "$WORKSPACE/api/2.0/postgres/projects/my-project/branches/production/endpoints/my-compute?update_mask=spec.suspension" \
  -H "Authorization: Bearer ${DATABRICKS_TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "projects/my-project/branches/production/endpoints/my-compute",
    "spec": {
      "suspend_timeout_duration": "300s"
    }
  }' | jq
```
