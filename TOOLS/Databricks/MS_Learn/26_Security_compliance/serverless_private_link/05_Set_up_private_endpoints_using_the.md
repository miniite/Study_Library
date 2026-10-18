---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/serverless_private_link/05_Set_up_private_endpoints_using_the"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/serverless-private-link"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure private connectivity to Azure resources - Set up private endpoints using the account console (Azure China)

[← Next steps](<04_Next_steps.md>) · [Configure Private Link to Azure App Gateway v2 (Azure China) →](<06_Configure_Private_Link_to_Azure_Ap.md>) · section 5/6 of [Configure private connectivity to Azure resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn about configuring Azure Private Link for serverless communication to Azure services
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/serverless-private-link](https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/serverless-private-link); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Create a network connectivity configuration (Azure China)

Databricks recommends sharing an NCC among workspaces in the same business unit and region. For example, if some workspaces use Private Link and other workspaces use different connectivity configurations, use separate NCCs for those use cases.

Note

Firewall enablement (subnet-based access) is not available in Azure China. Private endpoints are the only supported connectivity method for serverless compute in Azure China.

1. As an account admin, go to the [account console](https://accounts.databricks.azure.cn/).
2. In the sidebar, click **Security**.
3. Click **Network connectivity configurations**.
4. Click **Add network configuration**.
5. Type a name for the NCC.
6. Choose **China North 3** as the region. This must match your workspace region.
7. Click **Add**.

### Attach an NCC to a workspace (Azure China)

1. In the account console sidebar, click **Workspaces**.
2. Click your workspace's name.
3. Click **Update workspace**.
4. In the **Network connectivity configurations** field, select your NCC. If it's not visible, confirm that you've selected China North 3 as the Azure region for both the workspace and the NCC.
5. Click **Update**.
6. Wait 10 minutes for the change to take effect.
7. Restart any running serverless services in the workspace.

### Create private endpoint rules (Azure China)

You must create a private endpoint rule in your NCC for each Azure resource. For the list of resources supported in Azure China, see [Supported resources](<../manage_private_endpoint_rules.md#resources>).

1. Get a list of Azure resource IDs for all your destinations.
   1. In another browser tab, use the Azure portal navigate to your data source's Azure services.
   2. On its **Overview** page, look in the **Essentials** section.
   3. Click the **JSON View** link. The resource ID for the service is displayed at the top of the page.
   4. Copy that resource ID to another location. Repeat for all destinations. For more information about finding your resource ID, see [Azure Private Endpoint private DNS zone values](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-dns).
2. Switch back to your account console browser tab.
3. In the sidebar, click **Security**.
4. Click **Network connectivity configurations**.
5. Select the NCC that you created in the Create a network connectivity configuration (Azure China) step.
6. In **Private endpoint rules**, click **Add private endpoint rule**.
7. In the **Destination Azure resource ID** field, paste the resource ID for your resource.
8. In the **Azure subresource ID** field, specify the destination ID and subresource type. Each private endpoint rule must use a different subresource ID.
9. Click **Add**.
10. Wait a few minutes until all endpoint rules have the status `PENDING`.

### Approve the new private endpoints on your resources (Azure China)

The endpoints do not take effect until an admin approves them on the resource side. To approve using the Azure portal:

1. In the Azure portal, navigate to your resource.
2. In the sidebar, click **Networking**.
3. Click **Private endpoint connections**.
4. Click the **Private access** tab.
5. Under the **Private endpoint connections**, review the list of private endpoints.
6. Click the checkbox next to each one to approve, and click the **Approve** button above the list.
7. Return to your NCC in Azure Databricks and refresh the browser page until all endpoint rules have the status `ESTABLISHED`.

   ![Private endpoint list](<../../_media/serverless_network_security_endpoints_29_7971c1.png>)

### (Optional) Set your resources to disallow public network access (Azure China)

If you haven't already restricted your resources to allow-listed networks only, you can do so now.

1. Go to the Azure portal.
2. Navigate to your storage account for the data source.
3. In the sidebar, click **Networking**.
4. In the field **Public network access**, check the value. By default, the value is **Enabled from all networks**. Change this to **Disabled**
