---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/front_end_private_connect/13_Configure_private_connectivity_for"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure inbound Private Link for workspaces - Configure private connectivity for an existing workspace - Configure DNS for the general access endpoint

[← Configure private connectivity for an existing workspace - Allowlist your private endpoint to workspaces with context-based ingress](<12_Configure_private_connectivity_for.md>) · [Configure inbound Private Link for workspaces with managed disaster recovery →](<14_Configure_inbound_Private_Link_for.md>) · section 13/15 of [Configure inbound Private Link for workspaces](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 13/15)** - Learn how to configure Private Link for inbound connections.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After your private endpoint is registered and allowlisted, configure DNS so workspace traffic routes through the private endpoint using your custom domain, `<my-custom-account-name>.azuredatabricks.net`.

1. Create an Azure private DNS zone named `<my-custom-account-name>.azuredatabricks.net`. If you already configured a `general_access` private endpoint for inbound Private Link to your account-level resources (see [Configure inbound Private Link for account-level resources](<../front_end_private_connect_account.md>)), reuse the existing `<my-custom-account-name>.azuredatabricks.net` zone. For new zones, see [Create an Azure private DNS zone using the Azure portal](https://learn.microsoft.com/en-us/azure/dns/private-dns-getstarted-portal).
2. Link the private DNS zone to the VNet hosting your private endpoint. See [Link the virtual network](https://learn.microsoft.com/en-us/azure/dns/private-dns-getstarted-portal#link-the-virtual-network).

#### Create DNS A record

1. Go to your new private DNS zone.
2. Select the **Recordsets** tab under **DNS Management**.
3. Click **Add** to add a record set.
4. Configure the `A` record:
   - **Name**: `@`
   - **Type**: A
   - **IP address**: The private IP address from your private endpoint.
5. Click **OK** to save the record.

#### Verify DNS resolution

From a machine in your VNet or from a workspace job attached to your private DNS zone, confirm that DNS queries resolve to the private endpoint IP:

```bash
nslookup <my-custom-account-name>.azuredatabricks.net
```

Or use `dig`:

```bash
dig <my-custom-account-name>.azuredatabricks.net
```

Both commands return the private IP address of your private endpoint.

#### Verify VNet connectivity

If the VNet generating traffic differs from the VNet hosting the private endpoint, configure VNet peering or connectivity between them. See [Azure Private Endpoint DNS Integration Scenarios](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-dns-integration) for detailed guidance.
