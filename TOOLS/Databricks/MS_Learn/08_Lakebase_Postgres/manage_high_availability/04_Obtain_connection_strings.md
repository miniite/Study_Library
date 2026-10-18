---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/manage_high_availability/04_Obtain_connection_strings"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-high-availability"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage high availability - Obtain connection strings

[← Change the number of secondary compute instances](<03_Change_the_number_of_secondary_com.md>) · [overview ↑](<_index.md>) · section 4/4 of [Manage high availability](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Enable and configure high availability, manage read-only access to secondary compute instances, and obtain connection strings for Lakebase endpoints.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-high-availability](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-high-availability); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### UI

Click **Connect** on the primary compute to open the connection details dialog. The **Compute** dropdown lists both connection options for your high availability endpoint.

![Connection details dialog showing the Compute dropdown open with Primary and Secondary RO options, and the read-only connection string displayed](<../../_media/ha_connect_dialog_b132c8_02ca69.png>)

| Compute option | Connection string | Use for |
| --- | --- | --- |
| `Primary (name) ● Active` | `{endpoint-id}.database.{region}.databricks.com` | All writes and read/write connections |
| `Secondary (name) ● Active RO` | `{endpoint-id}-ro.database.{region}.databricks.com` | Read offload to secondary compute instances |

The `-ro` connection string is only available when **Allow access to read-only compute instances** is enabled.

### Python SDK

```python
from databricks.sdk import WorkspaceClient

w = WorkspaceClient()

endpoint = w.postgres.get_endpoint(
    name="projects/my-project/branches/production/endpoints/my-endpoint"
)

print(f"Read/write host: {endpoint.status.hosts.host}")
print(f"Read-only host:  {endpoint.status.hosts.read_only_host}")
```

### CLI

```bash
databricks postgres get-endpoint \
  projects/my-project/branches/production/endpoints/my-endpoint \
  -o json | jq '{rw_host: .status.hosts.host, ro_host: .status.hosts.read_only_host}'
```

### curl

```bash
curl -X GET "$DATABRICKS_HOST/api/2.0/postgres/projects/my-project/branches/production/endpoints/my-endpoint" \
  -H "Authorization: Bearer $DATABRICKS_TOKEN" \
  | jq '{rw_host: .status.hosts.host, ro_host: .status.hosts.read_only_host}'
```

For complete connection string reference, see [Connection strings](<../connection_strings.md>).

## Additional resources

- [High availability](<../high_availability/_index.md>) — concepts, failover behavior, and best practices
- [Service Level Agreement](<../high_availability/_index.md>) for Monthly Uptime Percentage commitments
- [Read replicas](<../read_replicas.md>) — standalone read replicas for additional read capacity without high availability
- [Connection strings](<../connection_strings.md>)
