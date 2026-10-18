---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/front_end_private_connect_account"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect-account"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure inbound Private Link for account-level resources

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect-account)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure inbound Private Link for Azure Databricks account-level resources, such as the account console and account-level Genie One.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect-account](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect-account); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Inbound Private Link for account-level resources is in Beta. Enable **Context-Based Ingress: Account Policy** to get started.

This page shows how to configure Private Link for inbound connectivity to account-level resources on the Azure Databricks platform (for example, the account console and account-level Genie One). This private connection allows external clients and users to access Azure Databricks account-level resources without traversing the public internet.

## Requirements

- Your Azure Databricks account must be on the Premium tier.
- You must be a Azure Databricks account admin to register private endpoints.
- You must have Network Contributor or equivalent permissions in Azure to create private endpoints.

Note

If you already configured a `general_access` private endpoint for inbound Private Link to your workspaces (see [Configure inbound Private Link for workspaces](<front_end_private_connect/_index.md>)), reuse the existing `general_access` private endpoint to access account-level resources. In this case, you only need to allowlist your private endpoint to account-level resources with context-based ingress and, optionally, disable public access.

## Configure inbound Private Link

### Create a private endpoint

This step creates a private endpoint in the [Azure portal](https://portal.azure.com) that connects to your Azure Databricks account-level resources.

#### Prepare VNet and subnet

1. Prepare a VNet and subnet to host the private endpoint. You can create a new VNet or reuse an existing one (such as your workspace VNet).
   - To create a new VNet, see [Create an Azure Virtual Network](https://learn.microsoft.com/en-us/azure/virtual-network/quick-create-portal).
   - To add a subnet, see [Add, change, or delete a virtual network subnet](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-manage-subnet).
2. Verify that **Private endpoint network policy** is **Disabled** in your subnet. This is the default setting. See [Manage network policies for private endpoints](https://learn.microsoft.com/en-us/azure/private-link/disable-private-endpoint-network-policy) for details.
3. If you reuse an existing workspace VNet, you must use or create a different subnet from the one used by the workspace.
4. If the VNet hosting the private endpoint differs from the VNet sending traffic, configure VNet peering or connectivity. See [Verify VNet connectivity](#verify-vnet-connectivity).

#### Deploy a private endpoint

1. In the Azure portal, search for **Private endpoints** in Microsoft Marketplace and select **Create**.
2. Enter a name and network interface name, and set the region to match your workspace VNet region.
3. Click **Next: Resource**.
4. Select **Connect to an Azure resource by resource ID or alias**.
5. In the **Resource ID or alias** field, enter the Private Link Service resource ID for `general_access` services for your region. See [Private Link Service Resource IDs for performance-intensive services and general access](https://learn.microsoft.com/en-us/azure/databricks/resources/ip-domain-region#service-direct-resource-ids) for the list of resource IDs.
6. In the **Target sub-resource** field, enter `general_access`.
7. Click **Next: Virtual Network**.
8. Select the virtual network and subnet you prepared in the [Prepare VNet and subnet](#prepare-vnet-subnet) section.
9. Click **Next: DNS**.
10. Leave **Integrate with private DNS zone** set to **No**. You configure DNS manually in a later step.
11. Click **Next: Tags**.
12. Click **Next: Review + create**.
13. Review the configuration and click **Create** to deploy the private endpoint.
14. After the deployment completes, record these values:
    - **Private endpoint name**: The name of your private endpoint.
    - **Resource GUID**: Go to the private endpoint resource, click **JSON view**, and find the value in `properties.resourceGuid`. This is required in Step 2.
    - **Private IP address**: In **JSON view**, find the IP address in `properties.customDnsConfigs[0].ipAddresses[0]`. This is required in Step 4.

Note

After deployment, the private endpoint connection state shows as **Pending**. This is expected. The endpoint remains in **Pending** state until you complete Step 2 (Register your private endpoint).

### Register your private endpoint

After you create your private endpoint in the Azure portal, register it with Azure Databricks.

1. Go to the Azure Databricks account console.
2. In the sidebar, click **Security** > **Networking** > **Endpoints** > **Register endpoint**.
3. Enter a descriptive name for your private endpoint registration.
4. Select the region that matches the region of the Azure private endpoint you're registering.
5. Paste the **Resource GUID** in the **Azure private endpoint resource GUID** field.
6. Click **Register new private endpoint**.

### Allowlist your private endpoint to account-level resources with context-based ingress

After you register your general access private endpoint, configure a private access policy for your account-level resources using context-based ingress. See [Context-based ingress control](<context_based_ingress/_index.md>) for more details.

1. In the account console, click **Security** in the sidebar.
2. Click **Context-based ingress & egress control** in the sidebar.
3. Under **Account level policy**, click **account-policy**.
4. Under **Private Network Access**, define your private access policy. By default, no registered endpoints are allowed.
   - To allowlist specific registered endpoints while denying all other endpoints, add an allow rule.
     1. Select the identities and account-level destinations you want to allow access to (by default, all identities and destinations are allowed).
     2. Then select **Source type** = **Selected private endpoints**, and select the general access private endpoint(s) you registered. A general access endpoint in any region can serve any account-level resource.
     3. Click **Confirm**.
     4. You can also add deny rules in your policy, which define exceptions to your allow rules.
   - To allowlist all registered endpoints, check **Allow access from all private endpoints**. By default, this option only includes the first 200 registered private endpoints. If your policy requires more than 200 endpoints, contact your account team for an increase.
5. Test your ingress policy in **Dry run mode** first, before switching it to **Enforced**.
6. **Save** your network policy. Context-based ingress policy updates take under 10 minutes to take effect.

Tip

There is only one network policy shared across all account-level resources. To configure different policies for different account-level resources, add multiple allow rules to different destinations.

### Configure DNS

After your private endpoint is registered and allowlisted, configure DNS so account-level traffic routes through the private endpoint using your custom domain (`<my-custom-account-name>.azuredatabricks.net`). If you don't want to use your custom domain to access account-level resources, you can also use `accounts.azuredatabricks.net`.

1. Create an Azure private DNS zone:
   - Named `<my-custom-account-name>.azuredatabricks.net` to use your custom domain.
   - Or named `accounts.azuredatabricks.net` if you don't want to use your custom domain.
2. For new zones, see [Create an Azure private DNS zone using the Azure portal](https://learn.microsoft.com/en-us/azure/dns/private-dns-getstarted-portal).
3. Link the private DNS zone to the VNet hosting your private endpoint. See [Link the virtual network](https://learn.microsoft.com/en-us/azure/dns/private-dns-getstarted-portal#link-the-virtual-network).

#### Create a DNS A record

1. Go to your new private DNS zone.
2. Select the **Recordsets** tab under **DNS Management**.
3. Click **Add** to add a record set.
4. Configure the A record:
   - **Name**: `*`
   - **Type**: A
   - **IP address**: The private IP address from your private endpoint (recorded in Step 1).
5. Click **OK** to save the record.

#### Verify DNS resolution

From a machine in your VNet, or from a workspace job attached to your private DNS zone, confirm that DNS queries resolve to the private endpoint IP:

```bash
nslookup <my-custom-account-name>.azuredatabricks.net
```

Or use `dig`:

```bash
dig <my-custom-account-name>.azuredatabricks.net
```

Both commands return the private IP address of your private endpoint.

#### Verify VNet connectivity

If the VNet generating traffic differs from the VNet hosting the private endpoint, configure VNet peering or connectivity between them. See [Azure Private Endpoint DNS Integration Scenarios](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-dns-integration-scenarios) for detailed guidance.

## Disable public access (optional)

Completing Private Link setup doesn't automatically block public internet access to your account-level resources. Public and private access are independent settings. To enforce private-only connectivity, restrict public network access with the account-level context-based ingress policy (see [Manage account context-based ingress policies](<manage_ingress_account.md>)) or account IP access lists (see [Configure IP access lists for the account console](<ip_access_list_account.md>)).

## Next steps

| Resource | Description |
| --- | --- |
| [Private Link concepts](<privatelink_concepts/_index.md>) | Concepts and architecture for private connectivity on Azure Databricks: AWS PrivateLink, Azure Private Link, and GCP Private Service Connect. |
| [Configure inbound Private Link for workspaces](<front_end_private_connect/_index.md>) | Learn how to configure Private Link for inbound connections. |
| [IP addresses and domains for Azure Databricks services and assets](https://learn.microsoft.com/en-us/azure/databricks/resources/ip-domain-region) | Learn about the IP and domains available for each region. |
