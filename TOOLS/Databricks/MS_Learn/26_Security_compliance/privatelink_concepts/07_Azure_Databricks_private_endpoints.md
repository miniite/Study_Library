---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/privatelink_concepts/07_Azure_Databricks_private_endpoints"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/concepts/privatelink-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Private Link concepts - Azure Databricks private endpoints

[← Subnet allocation and sizing](<06_Subnet_allocation_and_sizing.md>) · [overview ↑](<_index.md>) · section 7/7 of [Private Link concepts](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Concepts and architecture for private connectivity on Azure Databricks — AWS PrivateLink, Azure Private Link, and GCP Private Service Connect.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/concepts/privatelink-concepts](https://learn.microsoft.com/en-us/azure/databricks/security/network/concepts/privatelink-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks uses four distinct types of private endpoints to privatize traffic. Understand their different roles to implement them correctly.

- **Workspace endpoint (`databricks_ui_api`)**: This is the primary private endpoint for securing traffic to and from your workspace. It handles REST API calls for both inbound and classic compute plane Private Link.
- **Web authentication endpoint (`browser_authentication`)**: This is a specialized, additional endpoint required only to make Single Sign-On (SSO) work for web browser logins over a private connection. It's required for inbound and end-to-end connectivity.
- **General access endpoint (`general_access`)**: This private endpoint secures traffic to and from your workspace and account-level resources (for example, the account console and account-level Genie One). It can handle REST API calls for both inbound and classic compute plane Private Link, as well as browser authentication through SSO. It can serve custom URL traffic (for example, `<my-custom-account-name>.azuredatabricks.net`), and it can serve workspaces in different regions from a single endpoint. Azure Databricks still recommends using the `databricks_ui_api` and `browser_authentication` endpoints to serve workspace traffic requested through non-custom URLs, for ease of private DNS zone configuration. See [Configure inbound Private Link for workspaces](<../front_end_private_connect/_index.md>).
- **Service Direct endpoint (`service_direct`)**: This endpoint is needed to access performance-intensive services. See [Configure inbound Private Link for performance-intensive services](<../service_direct_privatelink/_index.md>).

For private endpoints, note the following:

- **Shared endpoints**: General access private endpoints can be shared across multiple workspaces and account-level resources in any region. For classic compute plane connectivity, a single set of private endpoints can serve all workspaces deployed in that VNet and region. Browser authentication endpoints can also be shared among workspaces within the same region.
- **Region-specific**: Private endpoints are region-specific resources. For `databricks_ui_api`, `browser_authentication`, and `service_direct` endpoints, workspaces in different regions require separate private endpoint configurations. For general access endpoints, workspaces in different regions can share a single endpoint in any region.

## Key considerations

Before you configure private connectivity, keep the following in mind:

- If you have a [Network Security Groups](https://learn.microsoft.com/en-us/azure/private-link/disable-private-endpoint-network-policy?tabs=network-policy-portal) policy enabled on the private endpoint, you must allow ports 443, 6666, 3306, and 8443-8451 for Inbound Security Rules in the network security group on the subnet where the private endpoint is deployed.
- To create a connection between your network and the Azure portal and its services, you might need to add Azure portal URLs to your allowlist. See [Allow the Azure portal URLs on your firewall or proxy server](https://learn.microsoft.com/en-us/azure/azure-portal/azure-portal-safelist-urls?tabs=public-cloud).
