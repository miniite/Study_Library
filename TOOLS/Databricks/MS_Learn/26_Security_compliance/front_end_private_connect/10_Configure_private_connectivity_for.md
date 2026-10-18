---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/front_end_private_connect/10_Configure_private_connectivity_for"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure inbound Private Link for workspaces - Configure private connectivity for an existing workspace - Create `general_access` private endpoint

[← Configure private connectivity for an existing workspace - Verify private network access](<09_Configure_private_connectivity_for.md>) · [Configure private connectivity for an existing workspace - Register your private endpoint →](<11_Configure_private_connectivity_for.md>) · section 10/15 of [Configure inbound Private Link for workspaces](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/15)** - Learn how to configure Private Link for inbound connections.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

To configure private access to workspaces using the general access endpoint, an account admin must turn on **Context-Based Ingress: Workspace Private Access Policies** from the account console **Previews** page. See  [Manage account-level previews](<../../25_Administration/manage_previews.md#account>).

Custom URLs are in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). See [Give your Azure Databricks account a custom URL](<../../25_Administration/custom_url.md>).

Create a private endpoint for custom URL access to your workspace. This step is only needed if you want to access your workspace with your custom URL, for example, `<my-custom-account-name>.azuredatabricks.net`.

Note

If you already use your custom URL for inbound Private Link to account-level resources (see [Configure inbound Private Link for account-level resources](<../front_end_private_connect_account.md>)), you can reuse the existing `general_access` private endpoint to access account-level resources. In this case, you only need to complete [Allowlist your private endpoint to workspaces with context-based ingress](#general-access-allowlist).

#### Prepare VNet and subnet

Prepare a VNet and subnet to host the private endpoint. You can create a new VNet or reuse an existing one, such as your workspace VNet.

1. To create a new VNet, see [Create an Azure Virtual Network](https://learn.microsoft.com/en-us/azure/virtual-network/quick-create-portal).
2. To add a subnet, see [Add, change, or delete a virtual network subnet](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-manage-subnet).
3. Verify that the **Private endpoint network policy** is **Disabled** in your subnet. This is the default setting. See [Manage network policies for private endpoints](https://learn.microsoft.com/en-us/azure/private-link/disable-private-endpoint-network-policy) for details.

If you reuse an existing workspace VNet, you must use or create a different subnet from the one used by the workspace. If the VNet hosting the private endpoint differs from the VNet sending traffic, configure VNet peering or connectivity. See [Verify VNet connectivity](#general-access-verify-vnet).

#### Deploy a private endpoint

1. In the Azure portal, search for **Private endpoints** in Microsoft Marketplace and select **Create**.
2. Enter a name and network interface name, and set the region to match your workspace VNet region.
3. Click **Next: Resource**.
4. Select **Connect to an Azure resource by resource ID or alias**.
5. In the **Resource ID or alias** field, enter the Private Link Service resource ID for `general_access` services for your region. See [Private Link Service Resource IDs for performance-intensive services and general access](https://learn.microsoft.com/en-us/azure/databricks/resources/ip-domain-region) for the list of resource IDs.
6. In the **Target sub-resource** field, enter `general_access`.
7. Click **Next: Virtual Network**.
8. Select the virtual network and subnet that you prepared in the [Prepare VNet and subnet](#general-access-endpoint) section.
9. Click **Next: DNS**.
10. Leave **Integrate with private DNS zone** set to **No**. You configure DNS manually later.
11. Click **Next: Tags**.
12. Click **Next: Review + create**.
13. Review the configuration and click **Create** to deploy the private endpoint.
14. After the deployment completes, record these values:
    - **Private endpoint name**: The name of your private endpoint.
    - **Resource GUID**: Go to the private endpoint resource, click **JSON view**, and find the value in `properties.resourceGuid`. This is required when you register your private endpoint.
    - **Private IP address**: In **JSON view**, find the IP address in `properties.customDnsConfigs[0].ipAddresses[0]`. This is required when you configure DNS.

Note

After deployment, the private endpoint connection state shows as **Pending**. This is expected. The endpoint remains in **Pending** state until you register your private endpoint.
