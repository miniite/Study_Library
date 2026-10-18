---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/manage_private_endpoint_rules"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/manage-private-endpoint-rules"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage private endpoint rules

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/manage-private-endpoint-rules)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to manage private endpoint rules for private connectivity from the serverless compute plane to your cloud resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/manage-private-endpoint-rules](https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/manage-private-endpoint-rules); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

Azure Databricks charges for networking costs when serverless workloads connect to customer resources, and when performance-intensive services egress data cross-region back to clients. See [Understand Databricks networking costs](<cost_management.md>).

This article describes how to manage private endpoint rules for private connectivity from serverless compute using the Azure Databricks account console. You can also use the [Network connectivity configurations API](https://docs.databricks.com/api/account/networkconnectivity).

To configure private connectivity for serverless compute, see [Configure private connectivity to Azure resources](<serverless_private_link/_index.md>) and [Configure private connectivity to resources in your VNet](<pl_to_internal_network.md>).

## View the connection status of a private endpoint rule

After you create a private endpoint rule, you can view its status on the **Network connectivity configurations** page under **Private endpoint rules**.

- `CREATING`: The private endpoint is being created. After it is created, the status changes to `PENDING`.
- `PENDING`: Pending approval on the resource.
- `ESTABLISHED`: Established on the resource.
- `REJECTED`: Rejected on the resource.
- `DISCONNECTED`: Disconnected on the resource.
- `EXPIRED`: Expired on the resource. A private endpoint rule expires after being in the `REJECTED`, `DISCONNECTED`, or `PENDING` state for 14 days.
- `CREATE_FAILED`: The private endpoint could not be created. Check the error message for details.

Most changes to private endpoint rules propagate to serverless compute within 10 minutes, but can take up to 24 hours to fully apply.

Note

Private endpoint rules are billed by Azure for each hour they exist, regardless of connection state. To stop incurring charges, delete the rule. See [Remove private endpoint rules](#delete).

## Remove private endpoint rules

You must be an Azure Databricks account administrator to remove a private endpoint.

1. As an account administrator, go to the account console.
2. In the sidebar, click **Security**.
3. Click **Network connectivity configurations**.
4. Select your NCC.
5. In **Private endpoint rules**, click the trash button ![Trash](<../_media/trash_icon_0e2a4a_62d2d7.png>) at the right of the rule you want to remove.

   If the rule is in `ESTABLISHED`, `REJECTED`, or `DISCONNECTED` state, Databricks might retain the private endpoint on your cloud resource for 1 day before permanently deleting it.

## Update a private endpoint rule

1. From the **Network connectivity configurations** page, select the NCC object attached to your private endpoint.
2. Go to the **Private endpoint rules** tab.
3. Find the private endpoint you want to change and click the kebab menu ![Kebab menu icon.](<../_media/overflowicon_bbbd31_68ea7c.svg>).

## Supported resources

### Azure

Private connectivity from serverless compute supports the following resources:

- Azure AI Search
- Azure AI Services
- Azure API Management
- Azure App Gateway v2 (REST API only)
- Azure App Service
- Azure Cache for Redis
- Azure Cosmos DB
- Azure Database for MySQL - Flexible Server
- Azure Database for MySQL - Single Server
- Azure Database for PostgreSQL - Flexible server
- Azure Database for PostgreSQL - Single server
- Azure Event Grid
- Azure Event Hub
- Azure Key Vault
- Azure Managed Redis
- Azure SQL Database
- Azure SQL Managed Instance
- Azure Storage
- Azure Service Bus
- Resources behind a Standard Load Balancer

Note

Some resources require a specific sub-resource type:

- For Azure Storage, specify `blob` or `dfs` as the sub-resource type for object storage access, or `web` for Azure Static Website hosting.
- For Azure Cosmos DB, specify `Sql` or `MongoDB` as the sub-resource type.

### Azure China

Private connectivity from serverless compute supports the following resources in Azure China:

- Azure AI Services
- Azure API Management
- Azure App Gateway v2 (REST API only)
- Azure App Service
- Azure Cache for Redis
- Azure Database for MySQL - Flexible Server
- Azure Database for MySQL - Single Server
- Azure Database for PostgreSQL - Flexible server
- Azure Database for PostgreSQL - Single server
- Azure Event Grid
- Azure Event Hub
- Azure Key Vault
- Azure Managed Redis
- Azure SQL Database
- Azure SQL Managed Instance
- Azure Storage
- Azure Service Bus
- Resources behind a Standard Load Balancer

Azure AI Search is not supported in Azure China.

For Azure Storage, private endpoints to the `web` sub-resource (used for Azure Static Website hosting) are not supported in Azure China. A private endpoint rule with `group_id` set to `web` might be created successfully and reach the `ESTABLISHED` state, but DNS resolution for `*.web.core.chinacloudapi.cn` fails from serverless compute. Use `blob` or `dfs` instead for object storage access.

## Next steps

| Resource | Description |
| --- | --- |
| [Configure private connectivity to resources in your VNet](<pl_to_internal_network.md>) | Use PrivateLink to establish secure and isolated access to your internal network resources from serverless compute, bypassing the public internet. |
| [Configure a firewall for serverless compute access](<serverless_firewall_config/_index.md>) | Implement a firewall to restrict and secure inbound and outbound network connections for your serverless compute environments. |
| [Understand Databricks networking costs](<cost_management.md>) | Learn about the costs associated with data transfer and connectivity when using private endpoints and serverless compute. |
