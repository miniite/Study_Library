---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/bigquery/02_Required_endpoints_and_connectivit"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/bigquery"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run federated queries on Google BigQuery - Required endpoints and connectivity checks

[← Requirements](<01_Requirements.md>) · [Create a connection →](<03_Create_a_connection.md>) · section 2/8 of [Run federated queries on Google BigQuery](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Learn how to configure Lakehouse Federation to run federated queries on Google BigQuery data that is not managed by Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/bigquery](https://learn.microsoft.com/en-us/azure/databricks/query-federation/bigquery); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Your Azure Databricks compute connects directly to Google APIs over HTTPS. BigQuery authenticates with a Google service account key, so the connector obtains and refreshes access tokens from the compute plane rather than the Azure Databricks control plane. Allowlisting compute egress to the endpoints below is therefore sufficient. If your compute has outbound network restrictions, allow these endpoints and confirm that compute can reach them before you create a connection or catalog.

### Required endpoints

Allow outbound HTTPS (port 443) from your Azure Databricks compute to the following Google endpoints:

- `bigquery.googleapis.com`: BigQuery REST API, used for metadata operations and the **Test connection** check.
- `bigquerystorage.googleapis.com`: BigQuery Storage API. The connector reads table data through the Storage API on Databricks Runtime 16.1 and above, so this endpoint is required for federated queries to return data. See [Materialization](#materialization).
- `oauth2.googleapis.com` and `accounts.google.com`: Google authentication endpoints used to authenticate the connection's service account. These are the hosts in the `token_uri` and `auth_uri` fields of the service account JSON. Your values might differ, so allow the hosts that appear in your downloaded file. See the authentication note in [Create a connection](#connection).

If your compute uses a custom DNS server, make sure it can resolve each of these hostnames. On networks that route Google traffic through a restricted virtual IP, confirm that your `*.googleapis.com` configuration covers the `googleapis.com` endpoints and that `accounts.google.com` also resolves.

Note

The **Test connection** check exercises the BigQuery REST API and the authentication endpoints, but it doesn't read data through the Storage API. A passing test doesn't confirm that `bigquerystorage.googleapis.com` is reachable, which federated queries require on Databricks Runtime 16.1 and above. Use the connectivity check below to validate every endpoint.

### Validate connectivity from compute

Before you create a connection, confirm that your compute can reach each required endpoint. Run the following check from a notebook attached to an all-purpose cluster that uses the same network configuration as the compute you plan to federate from.

A successful test confirms reachability only for classic compute that shares that network path, such as all-purpose clusters, job clusters, and pro SQL warehouses. Serverless SQL warehouses reach Google over a separate serverless egress path, so a passing cluster test doesn't confirm serverless connectivity. To control and verify serverless egress, see [What is serverless egress control?](<../../26_Security_compliance/network_policies.md>).

1. Attach a notebook to a cluster that uses your target network configuration.
2. Run the following shell command to test reachability to each endpoint:

   ```bash
   %sh
   for host in bigquery.googleapis.com bigquerystorage.googleapis.com oauth2.googleapis.com accounts.google.com; do
     nc -zv "$host" 443
   done
   ```
3. Confirm that each host reports a successful connection. A failure or timeout for any host means outbound traffic to that endpoint is blocked, or DNS resolution is failing on your compute.
