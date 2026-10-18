---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security/data_factory_private_link/01_Secure_communication_between_custo"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/12_Security"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-factory-private-link"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Azure Private Link for Azure Data Factory - Secure communication between customer networks and Data Factory

[← overview](<_index.md>) · [Configure private endpoint for communication between self-hosted IR and Data Factory →](<02_Configure_private_endpoint_for_com.md>) · section 1/4 of [Azure Private Link for Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn about how Azure Private Link works in Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-factory-private-link](https://learn.microsoft.com/en-us/azure/data-factory/data-factory-private-link); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can set up an Azure virtual network as a logical representation of your network in the cloud. Doing so provides the following benefits:

* You help protect your Azure resources from attacks in public networks.
* You let the networks and data factory securely communicate with each other.

You can also connect an on-premises network to your virtual network. Set up an Internet Protocol security VPN connection, which is a site-to-site connection. Or set up an Azure ExpressRoute connection. which is a private peering connection.

You can also install a self-hosted integration runtime (IR) on an on-premises machine or a virtual machine in the virtual network. Doing so lets you:

* Run copy activities between a cloud data store and a data store in a private network.
* Dispatch transform activities against compute resources in an on-premises network or an Azure virtual network.

Several communication channels are required between Azure Data Factory and the customer virtual network, as shown in the following table:

| Domain | Port | Description |
| ---------- | -------- | --------------- |
| `adf.azure.com` | 443 | The Data Factory portal is required by Data Factory authoring and monitoring. |
| `*.{region}.datafactory.azure.net` | 443 | Required by the self-hosted IR to connect to Data Factory. |
| `*.servicebus.windows.net` | 443 | Required by the self-hosted IR for interactive authoring. |
| `download.microsoft.com` | 443 | Required by the self-hosted IR for downloading the updates. |

> **Note**
> Disabling public network access applies only to the self-hosted IR, not to Azure IR and SQL Server Integration Services IR.

The communications to Data Factory go through Private Link and help provide secure private connectivity.

![Diagram that shows Private Link for Data Factory architecture.](<../../_media/private_link_architecture_76f9cf.png>)

Enabling Private Link for each of the preceding communication channels offers the following functionality:

- **Supported**:
   - You can author and monitor in the Data Factory portal from your virtual network, even if you block all outbound communications. If you create a private endpoint for the portal, others can still access the Data Factory portal through the public network.
   - The command communications between the self-hosted IR and Data Factory can be performed securely in a private network environment. The traffic between the self-hosted IR and Data Factory goes through Private Link.
- **Not currently supported**:
   - Interactive authoring that uses a self-hosted IR, such as test connection, browse folder list and table list, get schema, and preview data, goes through Private Link.
   Please notice that the traffic goes through private link if the self-contained interactive authoring is enabled. See [Self-contained Interactive Authoring](<../../08_Integration_Runtime_and_SSIS/create_self_hosted_integration_runtime/09_Ports_and_firewalls.md#self-contained-interactive-authoring>).

   > **Note**
   > Both "Get IP" and "Send log" are not supported when self-contained interactive authoring is enabled.

   - The new version of the self-hosted IR that can be automatically downloaded from Microsoft Download Center if you enable auto-update isn't supported at this time.

   For functionality that isn't currently supported, you need to configure the previously mentioned domain and port in the virtual network or your corporate firewall.

   Connecting to Data Factory via private endpoint is only applicable to self-hosted IR in Data Factory. It isn't supported for Azure Synapse Analytics.

> **Warning**
> If you enable Private Link Data Factory and block public access at the same time, store your credentials in Azure Key Vault to ensure they're secure.
