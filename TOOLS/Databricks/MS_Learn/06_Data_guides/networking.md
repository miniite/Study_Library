---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/networking"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/networking"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Networking recommendations for Lakehouse Federation

**Learn page** · `best-practice` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/query-federation/networking)

<!-- explainer:start -->
> **From Microsoft Learn** - Configure network paths from Azure Databricks compute to external databases for Lakehouse Federation, including restricted networks, custom DNS, and OAuth endpoints.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/networking](https://learn.microsoft.com/en-us/azure/databricks/query-federation/networking); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lakehouse Federation requires a network path between your Azure Databricks clusters or SQL warehouses and the external database system that you connect to. This page explains how to set up that path when either side has network access restrictions or a custom DNS server.

Consider the following when you set up network connectivity for Lakehouse Federation:

- All network traffic for federated queries is directly between Azure Databricks clusters (or SQL warehouses) and the external database system. Neither Unity Catalog nor the Azure Databricks control plane is on the network path.
- Connections that use OAuth have an additional requirement. When a connection authenticates with OAuth, the OAuth token exchange happens from the Azure Databricks control plane, not the compute plane. The control plane must be able to reach the external system's OAuth endpoint. Allowlisting only the compute plane is not sufficient for these connections. For connector-specific requirements, see the OAuth endpoint requirements in [Snowflake query federation limitations](<snowflake.md#query-federation-limitations>) and [Create a SQL Server connection](<sql_server/_index.md>).
- Azure Databricks compute (that is, clusters and SQL warehouses) always deploys in the cloud, but the external database system can be on-premises or hosted on any cloud provider, as long as there's a viable network path between your Azure Databricks compute and the external database.
- If you have inbound or outbound network restrictions on either Azure Databricks compute or the external database system, refer to the following sections for general guidance to help you create a viable network path.

For more information on networking in Azure Databricks workspaces, see [Networking](<../26_Security_compliance/network.md>).

## Database system and Azure Databricks compute both accessible from internet

The connection should work without any configuration.

## Database system has network access restrictions

If the external database system has inbound or outbound network access restrictions and the Azure Databricks cluster or SQL warehouse is accessible from the internet, configure one of the following network solutions to connect from classic compute resources:

- Stable egress IP on Azure Databricks compute.

  From the classic compute plane, set up a stable IP address with a load balancer, NAT gateway, internet gateway, or equivalent, and connect it to the subnet where Azure Databricks compute is deployed. This allows the compute resource to share a stable public IP address that can be allowlisted on the external database side.

- Private Link (only when the external database is on the same cloud as Azure Databricks compute)

  From the classic compute plane, configure a Private Link connection between the network where the database is deployed and the network where Azure Databricks compute is deployed.

From the serverless compute plane, Azure Private Link for the SQL Server connector is supported. See [Create private endpoint rules](<../26_Security_compliance/serverless_private_link/_index.md>).

## Azure Databricks compute has network access restrictions

If the external database system is accessible from the Internet and the Azure Databricks compute has inbound or outbound network access restrictions (which is only possible if you are on a customer-managed network), then perform one of the following configurations:

- Allowlist the hostname of the external database in the firewall rules of the subnet where Azure Databricks compute is deployed.

  If you choose to allowlist the external database IP address rather than hostname, make sure that the external database has a stable IP address.
- Private Link (only when the external database is on same cloud as Azure Databricks compute)

  Configure a Private Link connection between the network where the database is deployed and the network where Azure Databricks compute is deployed.

## Azure Databricks compute has a custom DNS server

If the external database system is accessible from the Internet and the Azure Databricks compute has a custom DNS server (which is only possible if you are on a customer-managed network), add the database system's hostname to your custom DNS server so that it can be resolved.

## Connector-specific networking

Some connectors have networking requirements beyond the general guidance on this page, such as required endpoints, connectivity checks, or private connectivity options. For these details, see the networking section of the relevant connection page:

- [Google BigQuery](<bigquery/_index.md>)
- [Snowflake](<snowflake.md#networking-considerations>)
