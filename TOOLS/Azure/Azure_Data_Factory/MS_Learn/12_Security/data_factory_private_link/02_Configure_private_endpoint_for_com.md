---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security/data_factory_private_link/02_Configure_private_endpoint_for_com"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-factory-private-link"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Private Link for Azure Data Factory - Configure private endpoint for communication between self-hosted IR and Data Factory

[← Secure communication between customer networks and Data Factory](<01_Secure_communication_between_custo.md>) · [DNS changes for private endpoints →](<03_DNS_changes_for_private_endpoints.md>) · section 2/4 of [Azure Private Link for Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn about how Azure Private Link works in Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-factory-private-link](https://learn.microsoft.com/en-us/azure/data-factory/data-factory-private-link); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section describes how to configure the private endpoint for communication between self-hosted IR and Data Factory.

### Create a private endpoint and set up a private link for Data Factory

The private endpoint is created in your virtual network for the communication between self-hosted IR and Data Factory. Follow the steps in [Set up a private endpoint link for Data Factory](#set-up-a-private-endpoint-link-for-data-factory).

### Make sure the DNS configuration is correct

Follow the instructions in [DNS changes for private endpoints](#dns-changes-for-private-endpoints) to check or configure your DNS settings.

### Put FQDNs of Azure Relay and Download Center into the allowed list of your firewall

If your self-hosted IR is installed on the virtual machine in your virtual network, allow outbound traffic to below FQDNs in the NSG of your virtual network.

If your self-hosted IR is installed on the machine in your on-premises environment, allow outbound traffic to below FQDNs in the firewall of your on-premises environment and NSG of your virtual network.

| Domain | Port | Description |
| ---------- | -------- | --------------- |
| `*.servicebus.windows.net` | 443 | Required by the self-hosted IR for interactive authoring |
| `download.microsoft.com` | 443 | Required by the self-hosted IR for downloading the updates |

If you don't allow the preceding outbound traffic in the firewall and NSG, self-hosted IR is shown with a **Limited** status. But you can still use it to execute activities. Only interactive authoring and auto-update don't work.

> **Note**
> If one data factory (shared) has a self-hosted IR and the self-hosted IR is shared with other data factories (linked), you only need to create a private endpoint for the shared data factory. Other linked data factories can leverage this private link for the communications between self-hosted IR and Data Factory.

> **Note**
> We do not currently support establishing a private link between a self-hosted integration runtime and a Synapse Analytics workspace. And the self-hosted integration runtime can still communicate with Synapse even when data exfiltration protection is enabled on the Synapse workspace.
