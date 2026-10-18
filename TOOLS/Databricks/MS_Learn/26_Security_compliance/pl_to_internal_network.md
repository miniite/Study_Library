---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/pl_to_internal_network"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/pl-to-internal-network"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure private connectivity to resources in your VNet

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/pl-to-internal-network)

<!-- explainer:start -->
> **From Microsoft Learn** - Configure private connectivity to resources in your VNet
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/pl-to-internal-network](https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/pl-to-internal-network); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

Azure Databricks charges for networking costs when serverless workloads connect to customer resources, and when performance-intensive services egress data cross-region back to clients. See [Understand Databricks networking costs](<cost_management.md>).

This page explains how to use the Azure Databricks account console to configure Private Link connections from serverless compute to resources in your virtual network (VNet) through an Azure load balancer.

![Private connectivity to resources in your VPC.](<../_media/pl_azure_cfdc63_a043a2.png>)

Configuring private connectivity for serverless compute provides:

- **A dedicated and private connection:** Your private endpoint is exclusively tied to your Azure Databricks account, ensuring that access to your VNet resources is restricted to authorized workspaces only. This creates a secure, dedicated communication channel.
- **Enhanced data exfiltration mitigation:** While Azure Databricks Serverless with Unity Catalog offers built-in data exfiltration protection, Private Link provides an additional layer of network defense. By placing your VNet resources in a private subnet and controlling access through dedicated private endpoints, you significantly reduce the risk of unauthorized data movement outside your controlled network environment.

## Requirements

- Your account and workspace must be on the Premium plan.
- You are the account admin of your Azure Databricks account.
- You have at least one workspace using serverless compute. For supported regions, see [Serverless availability](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#serverless-availability).
- Your load balancer has a virtual network and subnet, and your resource is located in this subnet.
- Each Azure Databricks account can have up to 10 NCCs per region.
- Each region can have 100 private endpoints, distributed as needed across 1-10 NCCs.
- Each NCC can be attached to up to 50 workspaces.
- Each private endpoint rule for private connectivity to resources in your VNet supports up to 100 domain names.
- DNS chasing and DNS redirect are not supported. All domain names must resolve directly to the backend resources.

## Configure private connectivity in Azure

### Create an Azure load balancer

Create an Azure Load Balancer that serves as the frontend for your VNet resources. This load balancer is linked to your Private Link service.

To create a load balancer, follow the instructions in the [Quickstart: Create an internal load balancer to load balance VMs using the Azure portal](https://learn.microsoft.com/en-us/azure/load-balancer/quickstart-load-balancer-standard-internal-portal). Complete the following:

1. **Create a load balancer resource.**
2. **Add a frontend IP configuration:** This is the entry point for your Private Link service.
3. **Add a backend pool:** This pool contains the IP addresses of your VNet resources.
4. **Create a Health Probe:** Configure a health probe to monitor the availability of your backend resources.
5. **Add Load Balancing Rules:** Define rules to distribute incoming traffic to your backend pool.

### Create a Private Link service

You must create a Private Link service to securely expose your load balancer to your private endpoint. Verify the Private Link service is created in the **same region** as your load balancer.

For instructions, refer to the Azure documentation: [Create a Private Link service using the Azure portal](https://learn.microsoft.com/en-us/azure/private-link/create-private-link-service-portal?tabs=dynamic-ip).

### Create or use an existing Network connectivity configurations (NCC) object

The NCC object in Azure Databricks defines the private connectivity settings for your workspaces. Skip this step if an NCC already exists. To create an NCC object:

1. As an account admin, go to the account console.
2. In the sidebar, click **Security**.
3. Click **Network connectivity configurations**.
4. Click **Add network configuration**.
5. Enter a name for the NCC.
6. Choose the region. This must match your workspace region.
7. Click **Add**.

### Create a private endpoint

This step links your Private Link service to your Azure Databricks NCC. To create a private endpoint:

1. In the [account console](https://accounts.azuredatabricks.net), click **Security**.
2. Click **Network connectivity configurations**.
3. Select the NCC object you created in Step 3.
4. In the **Private endpoint rules** tab, click **Add private endpoint rule**.
5. In the **Azure resource ID** field, paste the full resource ID of your Private Link service. Find this ID in the Azure portal on the **Overview** page of your Private Link service. Example ID: `/subscriptions/\<subscription-id\>/resourceGroups/\<resource-group-name\>/providers/Microsoft.Network/privateLinkServices/\<private-link-service-name\>`.
6. In the **Domain names** field, add the custom domain names that your VNet resources use. These domain names must map to the IP configurations in your load balancer's backend pool. Enter the DNS name of the specific resource instance that clients use to connect—not a service-level or wildcard domain. Domains using private-use TLDs (such as `.internal`, `.localhost`, or `.test`) are not supported.
7. Click **Add**.
8. Confirm that the **Status** column for your newly added private endpoint rule is `PENDING`.

Note

Domains added as Private Link entries are implicitly allowlisted in network policies.

### Accept the private endpoint on your resource

After creating the private endpoint rule in Databricks, you must approve the connection request in the Azure portal. To approve the connection:

1. Navigate to the **Private Link center** from the Azure portal.
2. Select **Private Link services**.
3. Find and select the Private Link service associated with your load balancer.
4. In the left sidebar under **Settings**, select **Private endpoint connections**.
5. Select the pending private endpoint.
6. Click **Approve** to accept the connection.
7. When prompted, select **Yes**.
8. After approval, the connection state changes to **Approved**.

It can take ten minutes for the connection to fully establish.

### Confirm private endpoint status

Verify the private endpoint connection is successfully established from the Azure Databricks side. To confirm the connection:

1. Refresh the **Network connectivity configurations** page in the Azure Databricks account console.
2. On the **Private endpoint rules** tab, confirm that the **Status** column for your new private endpoint is `ESTABLISHED`.

### Attach the NCC to one or more workspaces

This step associates your configured private connectivity with your Azure Databricks workspaces. Skip this step if your workspace is already attached to the desired NCC. To attach the NCC to a workspace:

1. Navigate to **Workspaces** in the left-hand navigation.
2. Select an existing workspace.
3. Under the **Networking** category, select the **Network connectivity configuration** dropdown and choose the NCC you've created.
4. Repeat for all workspaces you'd like this NCC to apply to.

Note

NCCs are regional objects that can only be attached to workspaces in the same region.

## Next steps

| Resource | Description |
| --- | --- |
| [Configure private connectivity to Azure resources](<serverless_private_link/_index.md>) | Use Private Link to establish secure and isolated access to Azure services from your virtual network, bypassing the public internet. |
| [Manage private endpoint rules](<manage_private_endpoint_rules.md>) | Control network traffic to and from your Azure private endpoints by defining specific rules that permit or deny connections. |
| [Configure a firewall for serverless compute access](<serverless_firewall_config/_index.md>) | Implement a firewall to restrict and secure inbound and outbound network connections for your serverless compute environments. |
| [Understand Databricks networking costs](<cost_management.md>) | Data transfer and connectivity refer to moving data into and out of Azure Databricks serverless environments. Networking charges for serverless products only apply to customers using Azure Databricks serverless compute. |
