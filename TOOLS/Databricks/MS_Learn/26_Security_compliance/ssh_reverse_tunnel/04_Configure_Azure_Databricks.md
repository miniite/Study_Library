---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/ssh_reverse_tunnel/04_Configure_Azure_Databricks"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/ssh-reverse-tunnel"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to on-premises resources using an SSH reverse tunnel - Configure Azure Databricks

[← Tunnel proxy hub](<03_Tunnel_proxy_hub.md>) · [High availability and pipeline resilience →](<05_High_availability_and_pipeline_res.md>) · section 4/5 of [Connect to on-premises resources using an SSH reverse tunnel](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Configure an SSH reverse tunnel to connect Azure Databricks classic and serverless compute to on-premises resources without opening inbound firewall access.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/ssh-reverse-tunnel](https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/ssh-reverse-tunnel); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Create a connection to your on-premises resource using the load balancer frontend IP. Select the tab for your compute type.

Note

The following examples use MySQL. For other databases, substitute the connection type, port, and JDBC driver Maven coordinate.

### Classic compute

Before connecting, confirm that peering between the proxy hub VNet and your Azure Databricks workspace VNet is active. Then use the load balancer frontend private IP in your connection configuration:

```sql
CREATE CONNECTION mysql_onprem TYPE mysql
OPTIONS (
  host '<lb-frontend-ip>',
  port '3306',
  user '<db-user>',
  password '<db-password>'
);

CREATE FOREIGN CATALOG onprem_catalog
USING CONNECTION mysql_onprem
OPTIONS (database '<db-name>');
```

Queries fail in Shared access mode because classloader isolation prevents executors from accessing Maven-based JDBC drivers. Use Single User access mode to verify the driver is available across the entire cluster. Before creating the connection, add the JDBC driver's Maven coordinate (`mysql:mysql-connector-java:8.0.33`) to the Unity Catalog allowlist with Catalog Explorer or the artifact allowlists REST API. See [Add Maven coordinates to the allowlist](<../../18_Compute/allowlist.md#maven>).

### Serverless compute

1. As an account administrator, go to the account console.
2. In the sidebar, click **Security**.
3. Click **Network connectivity configurations** and create an NCC for your workspace region.
4. In the NCC, add a private endpoint rule and enter the service resource ID.
5. Attach the NCC to your workspace and wait 10–15 minutes for propagation.
6. Approve the private endpoint connection on the private connectivity service:

   ```bash
   az network private-link-service connection update \
     --service-name <pls-name> \
     --resource-group <rg> \
     --name "<connection-name>" \
     --connection-status Approved
   ```
7. Create the connection using the private endpoint domain:

   ```sql
   CREATE CONNECTION mysql_onprem_serverless TYPE mysql
   OPTIONS (
     host '<pe-domain>',
     port '3306',
     user '<db-user>',
     password '<db-password>'
   );
   ```

The **Test Connection** button in the Azure Databricks UI does not work for private endpoint connections. Skip it and create the connection directly.

### Lakeflow Connect CDC

The Lakeflow Connect gateway runs on classic compute in your workspace VNet and reaches the proxy VMs through peering. Use the load balancer frontend private IP as the connection host, not the IP of an individual proxy VM. See [High availability and pipeline resilience](#ha).

Before creating a CDC pipeline, complete the following steps for your database engine:

1. **Enable change logging**: Configure your database to log row-level changes (for example, binary logging in MySQL, logical replication in PostgreSQL, or supplemental logging in Oracle).
2. **Grant replication permissions**: Provide the pipeline user with the permissions required to read change logs and perform snapshots. Refer to the connector documentation for your specific database.
3. **Set log retention**: Configure log retention to at least seven days. If the CDC gateway is offline when logs expire, the pipeline must perform a full re-snapshot of all source tables.

For engine-specific configuration, see the [Lakeflow Connect connector documentation](https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/).
