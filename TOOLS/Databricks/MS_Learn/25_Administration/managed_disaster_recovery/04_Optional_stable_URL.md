---
id: "TOOLS/Databricks/MS_Learn/25_Administration/managed_disaster_recovery/04_Optional_stable_URL"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/managed-disaster-recovery"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Managed disaster recovery - Optional: stable URL

[← Configuration prerequisites](<03_Configuration_prerequisites.md>) · [Set up replication →](<05_Set_up_replication.md>) · section 4/11 of [Managed disaster recovery](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/11)** - Use managed disaster recovery to replicate your Azure Databricks deployment across regions and fail over from the account console.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/managed-disaster-recovery](https://learn.microsoft.com/en-us/azure/databricks/admin/managed-disaster-recovery); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks recommends using the stable URL. The stable URL always resolves to the current primary workspace, so clients that connect through it do not need to be reconfigured after a failover. The original workspace URL remains valid for direct access to that workspace, but after a failover it keeps pointing to the old primary, now the secondary. Point the following downstream clients at the stable URL instead of the original workspace URL:

- The Azure Databricks web UI.
- JDBC and ODBC connections to SQL warehouses.
- Direct REST API requests.

Stable URLs are supported with front-end (inbound) Private Link. With inbound Private Link, the stable URL uses your custom URL with a stable connection ID rather than the standard workspace URL format.

For example, the stable URL takes the form `<my-custom-url>.azuredatabricks.net/?w=stable_connection_id`. See [Configure inbound Private Link for workspaces with managed disaster recovery](<../../26_Security_compliance/front_end_private_connect/_index.md>).

### Connect clients to the stable URL

Clients connect through the stable URL the same way they connect to a workspace URL, with two differences: use the stable URL's host instead of the original workspace URL, and identify the workspace with the stable connection ID in the `w` query parameter. Authenticate with account-level OAuth.

#### JDBC and ODBC connections to SQL warehouses

Set the **Server hostname** to the stable URL's host, then append `?w=stable_connection_id` to the warehouse **HTTP path**:

```
/sql/1.0/warehouses/<warehouse-id>?w=stable_connection_id
```

Get the warehouse ID from the **HTTP path** on the warehouse's **Connection details** tab (see [Get connection details for an Azure Databricks compute resource](https://learn.microsoft.com/en-us/azure/databricks/integrations/compute-details)). Use the same port and driver settings you would use with the original workspace URL.

#### Direct REST API requests

Send requests to the stable URL's host and add the `w=stable_connection_id` query parameter to the request. For example, to list clusters:

```
GET https://<my-custom-url>/api/2.0/clusters/list?w=stable_connection_id
```
