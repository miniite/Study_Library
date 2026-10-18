---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/firewall_support/03_Connect_services_outside_Azure_Dat"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/storage/firewall-support"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable firewall support for your workspace storage account - Connect services outside Azure Databricks to the storage account

[← Requirements](<02_Requirements.md>) · [Connections from serverless compute →](<04_Connections_from_serverless_comput.md>) · section 3/6 of [Enable firewall support for your workspace storage account](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn how to enable firewall support for your Azure workspace storage account to limit access to authorized resources and networks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/storage/firewall-support](https://learn.microsoft.com/en-us/azure/databricks/security/network/storage/firewall-support); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Create private endpoints to the storage account

Create two private endpoints to your workspace storage account from your VNet that you used for VNet injection for the **Target sub-resource** values: `dfs` and `blob`.

Note

If you receive a deny assignment error on your managed resource group, your workspace might predate the current managed resource group permissions model. Contact your Azure Databricks account team to update the managed resource group configuration before you proceed.

If you receive a warning about running compute resources, stop all compute in your workspace before you follow steps 1 through 4.

1. Go to your workspace.
2. Under **Essentials**, click the name of the **Managed Resource Group**.
3. Under **Resources**, note the name of your workspace storage account. The name usually begins with `dbstorage`.
4. In the search box at the top of the portal, enter and select **Private endpoint**.
5. Click **+ Create**.
6. In the **Resource Group** name field, set your resource group.

   Important

   The resource group must not be the same as the managed resource group that your workspace storage account is in.
7. In the **Name** field, enter a unique name for this private endpoint:

   - For the first private endpoint you create for each source network, create a DFS endpoint. Azure Databricks recommends that you add the suffix `-dfs-pe`.
   - For the second private endpoint you create for each source network, create a Blob endpoint. Azure Databricks recommends that you add the suffix `-blob-pe`.

   The **Network Interface Name** field auto-populates.
8. Set the **Region** field to the region of your workspace.
9. Click **Next: Resource**.
10. In **Connection method**, select **Connect to an Azure resource in my directory.**
11. In **Subscription**, select the subscription that your workspace is in.
12. In **Resource type**, select **Microsoft.Storage/storageAccounts**.
13. In **Resource**, select your workspace storage account.
14. In **Target sub-resource**, select the target resource type.

    - For the first private endpoint you create for each source network, set this to **dfs**.
    - For the second private endpoint you create for each source network, set this to **blob**.
15. Click **Next: Virtual Network**.
16. In the **Virtual network** field, select a VNet.
17. In the subnet field, set the subnet to the separate subnet you have for the private endpoints for the storage account.

    This field might auto-populate with the subnet for your private endpoints, but you might need to set it explicitly. Don't use the two workspace subnets for basic Azure Databricks workspace functionality, which are typically called `private-subnet` and `public-subnet`.
18. Change the **Private IP configuration** and **Application security group** defaults if needed.
19. Click **Next: DNS**. The DNS tab auto-populates to the right subscription and resource group that you previously selected. Change them if needed.

    Note

    If no private DNS zone for the target sub-resource type (dfs or blob) is attached to the workspace VNet, Azure creates a new private DNS zone. If a private DNS zone for that sub-resource type already exists on the workspace VNet, Azure automatically selects it. A VNet can have only one private DNS zone per sub-resource type.
20. Click **Next: Tags** and add tags if desired.
21. Click **Next: Review + create** and review the fields.
22. Click **Create**.

### Configure private endpoints for Cloud Fetch client VNets (recommended)

Cloud Fetch is a mechanism in ODBC and JDBC that fetches data in parallel through cloud storage to deliver data faster to BI tools. If you fetch query results larger than approximately 5 MiB from BI tools, you're likely using Cloud Fetch.

Note

If you use the Microsoft Fabric Power BI service with Azure Databricks and enable firewall support on the workspace storage account, you must configure either a virtual network data gateway or an on-premises data gateway to allow private access to the storage account. This ensures that the Fabric Power BI service can continue to access the workspace storage account and that Cloud Fetch continues to function correctly.

This requirement does not apply to Power BI Desktop.

If you use Cloud Fetch, create private endpoints to the workspace storage account from the VNets of your Cloud Fetch clients.

For each source network for Cloud Fetch clients, create two private endpoints that use two different **Target sub-resource** values: `dfs` and `blob`. See [Create private endpoints to the storage account](#create-private-endpoints-main) for detailed steps. In those steps, for the **Virtual network** field when creating the private endpoint, be sure that you specify your source VNet for each Cloud Fetch client.

### Confirm endpoint approvals

After you create all private endpoints to the storage account, verify that they're approved. They might auto-approve, or you might need to approve them on the storage account.

1. Go to your workspace in the Azure portal.
2. Under **Essentials**, click the name of the **Managed Resource Group**.
3. Under **Resources**, click the resource of type **Storage account** that has a name that begins with `dbstorage`.
4. In the sidebar, click **Networking**.
5. Click **Private endpoint connections**.
6. Check the **Connection state** to confirm they say **Approved** or select them and click **Approve**.
