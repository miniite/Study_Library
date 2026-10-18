---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/udr"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/udr"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# User-defined route settings for Azure Databricks

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/udr)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure user-defined route settings for Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/udr](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/udr); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If your Azure Databricks workspace is [deployed to your own virtual network (VNet)](<vnet_inject/_index.md>), you can use custom routes, also known as [user-defined routes (UDR)](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-udr-overview#user-defined), to ensure that network traffic is routed correctly for your workspace. For example, if you [connect the virtual network to your on-premises network](<on_prem_network/_index.md>), traffic may be routed through the on-premises network and unable to reach the Azure Databricks control plane. User-defined routes can solve that problem.

You need a UDR for every type of outbound connection from the VNet. You can use both Azure service tags and IP addresses to define network access controls on your user-defined routes. Databricks recommends using Azure service tags to prevent service outages due to IP changes.

## Configure user-defined routes with Azure service tags

Databricks recommends that you use [Azure service tags](https://learn.microsoft.com/en-us/azure/virtual-network/service-tags-overview), which represent a group of IP address prefixes from a given Azure service. Microsoft manages the address prefixes encompassed by the service tag and automatically updates the service tag as addresses change. This helps to prevent service outages due to IP changes and removes the need to periodically look up these IPs and update them in your route table. However, if your organization policies disallow service tags, you can optionally [specify the routes as IP addresses](#ip-addresses).

Using service tags, your user-defined routes should use the following rules and associate the route table to your virtual network's public and private subnets.

| Source | Address prefix | Next hop type |
| --- | --- | --- |
| Default | `AzureDatabricks` | Internet |
| Default | `Storage` | Internet |
| Default | `EventHub` | Internet |

Note

You can choose to add the Microsoft Entra ID service tag to facilitate Microsoft Entra ID authentication from Azure Databricks clusters to Azure resources.

If [Azure Private Link](<privatelink_concepts/_index.md>) is enabled on your workspace, the Azure Databricks service tag isn't required.

The Azure Databricks service tag represents IP addresses for the required outbound connections to the Azure Databricks control plane, the [secure cluster connectivity (SCC)](<secure_cluster_connectivity/_index.md>), and the Azure Databricks web application. You must also open port 3306 for egress traffic in your network security group to allow connectivity to the legacy Hive metastore.

Databricks uses Azure-provided service tags for these connections. The Azure Storage service tag is for access to artifact Blob storage and log Blob storage, and the Azure Event Hubs service tag is for logging to Azure Event Hubs. Because Azure defines these tags at the service level, they cover the entire Azure Storage and Azure Event Hubs services, not only the Azure Databricks endpoints.

Some service tags allow more granular control by restricting IP ranges to a specified region. For example, a route table for an Azure Databricks workspace in the West US regions might look like:

| Name | Address prefix | Next hop type |
| --- | --- | --- |
| adb-servicetag | AzureDatabricks | Internet |
| adb-storage | Storage.WestUS | Internet |
| adb-eventhub | EventHub.WestUS | Internet |

Important

If you use region-scoped service tags, note that some region endpoints may reside in a different Azure region than the primary storage endpoint. For example, a workspace in Japan East has its secondary artifact storage in Japan West. In this case, you must add a service tag for the secondary region as well. To review the FQDNs for your workspace's region, see [Metastore, artifact Blob storage, system tables storage, log Blob storage, and Event Hubs endpoint IP addresses](https://learn.microsoft.com/en-us/azure/databricks/resources/ip-domain-region#metastore-etc).

To get the service tags required for user-defined routes, see [Virtual network service tags](https://learn.microsoft.com/en-us/azure/virtual-network/service-tags-overview#available-service-tags).

## Configure user-defined routes with IP addresses

Databricks recommends that you use [Azure service tags](https://learn.microsoft.com/en-us/azure/virtual-network/service-tags-overview), but if your organization policies don't allow service tags, you can use IP addresses to define network access controls on your user-defined routes.

The details vary based on whether [secure cluster connectivity (SCC)](<secure_cluster_connectivity/_index.md>) is enabled for the workspace:

- If secure cluster connectivity is *enabled* for the workspace, you need a UDR to allow the clusters to connect to the secure cluster connectivity relay in the control plane. Be sure to include the systems marked as *SCC relay IP* for your region.
- If secure cluster connectivity is *disabled* for the workspace, there is an inbound connection from the Control Plane NAT, but the low-level TCP SYN-ACK to that connection technically is outbound data that requires a UDR. Be sure to include the systems marked as *Control Plane NAT IP* for your region.

Your user-defined routes should use the following rules and associate the route table to your virtual network's public and private subnets.

| Source | Address prefix | Next hop type |
| --- | --- | --- |
| Default | Control plane NAT IP (if SCC is disabled) | Internet |
| Default | SCC relay IP (if SCC is enabled) | Internet |
| Default | Webapp IP | Internet |
| Default | Metastore IP | Internet |
| Default | Artifact Blob storage IP | Internet |
| Default | Log Blob storage IP | Internet |
| Default | Workspace storage IP - Blob Storage endpoint | Internet |
| Default | Workspace storage IP - ADLS (`dfs`) endpoint | Internet |
| Default | Event Hubs IP | Internet |

If [Azure Private Link](<privatelink_concepts/_index.md>) is enabled on your workspace, your user-defined routes should use the following rules and associate the route table to your virtual network's public and private subnets.

| Source | Address prefix | Next hop type |
| --- | --- | --- |
| Default | Metastore IP | Internet |
| Default | Artifact Blob storage IP | Internet |
| Default | Log Blob storage IP | Internet |
| Default | Event Hubs IP | Internet |

To get the IP addresses required for user-defined routes, use the tables and instructions in [Azure Databricks regions](https://learn.microsoft.com/en-us/azure/databricks/resources/supported-regions), specifically:

- [Azure Databricks control plane addresses](https://learn.microsoft.com/en-us/azure/databricks/resources/ip-domain-region#control-plane-ip-addresses)
- [DBFS root storage IP address](https://learn.microsoft.com/en-us/azure/databricks/resources/ip-domain-region#dbfs-blob)
- [Metastore, artifact Blob storage, system tables storage, log Blob storage, and Event Hubs endpoint IP addresses](https://learn.microsoft.com/en-us/azure/databricks/resources/ip-domain-region#metastore-etc)
