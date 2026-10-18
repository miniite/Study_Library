---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/front_end_private_connect/15_Custom_DNS_configuration"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure inbound Private Link for workspaces - Custom DNS configuration

[← Configure inbound Private Link for workspaces with managed disaster recovery](<14_Configure_inbound_Private_Link_for.md>) · [overview ↑](<_index.md>) · section 15/15 of [Configure inbound Private Link for workspaces](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 15/15)** - Learn how to configure Private Link for inbound connections.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect](https://learn.microsoft.com/en-us/azure/databricks/security/network/front-end/front-end-private-connect); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When using a private inbound endpoint with your own custom DNS, you must verify that both the workspace URL and the SSO (single sign-on) authentication URLs resolve correctly to the private endpoint's IP address.

### Recommended: Conditional forwarding

The most reliable method is to configure your DNS server to forward queries for all Databricks domains to Azure's internal DNS.

1. Set up conditional forwarding for the following domains to your Azure DNS server:
   - `*.azuredatabricks.net`
   - `*.privatelink.azuredatabricks.net`
   - `*.databricksapps.com`
   - Your custom URL: `<my-custom-account-name>.azuredatabricks.net`
2. Verify that your VNet links to the Azure Private DNS Zone.

This allows Azure to automatically resolve all necessary hostnames, including SSO and workspace URLs, to your private endpoint's IP address.

### Alternative: Manual A Records

If conditional forwarding is not an option, you must manually create DNS `A` records.

1. Workspace URL: Create an `A` record mapping your per-workspace URL, such as `adb-1111111111111.15.azuredatabricks.net`, to the private endpoint IP address.
2. SSO Authentication URL: Create an `A` record mapping the regional SSO URL, such as `westus.pl-auth.azuredatabricks.net`, to the private endpoint IP address.
3. Your custom URL: Create an `A` record mapping your custom URL, such as `<my-custom-account-name>.azuredatabricks.net`, to the private endpoint IP address.

Some Azure regions use multiple control plane instances for SSO. You might need to create several `A` records for authentication. Contact your Azure Databricks account team for the complete list of domains for your region.

## Additional resources

| Resource | Description |
| --- | --- |
| [Classic compute plane networking](<../classic.md>) | Learn how to secure your Azure Databricks control plane to the classic compute plane with networking security features. |
| [Configure IP access lists for workspaces](<../ip_access_list_workspace.md>) | Learn how to limit Azure Databricks workspace access to the authorized IP addresses only. |
