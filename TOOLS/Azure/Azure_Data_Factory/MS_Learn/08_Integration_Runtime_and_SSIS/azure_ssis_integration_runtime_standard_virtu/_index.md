---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/azure_ssis_integration_runtime_standard_virtu"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/azure-ssis-integration-runtime-standard-virtual-network-injection"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Standard virtual network injection method

**Learn page, split into 9 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/azure-ssis-integration-runtime-standard-virtual-network-injection)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure a virtual network for standard injection of Azure-SSIS integration runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/azure-ssis-integration-runtime-standard-virtual-network-injection](https://learn.microsoft.com/en-us/azure/data-factory/azure-ssis-integration-runtime-standard-virtual-network-injection); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

When using SQL Server Integration Services (SSIS) in Azure Data Factory (ADF) or Synapse Pipelines, there are two methods for you to join your Azure-SSIS integration runtime (IR) to a virtual network: standard and express. If you use the standard method, you need to configure your virtual network to meet these requirements:

- Make sure that *Microsoft.Batch* is a registered resource provider in Azure subscription that has the virtual network for your Azure-SSIS IR to join. For detailed instructions, see the [Register Azure Batch as a resource provider](<../azure_ssis_integration_runtime_virtual_networ/_index.md>) section.

- Make sure that the user creating Azure-SSIS IR is granted the necessary role-based access control (RBAC) permissions to join the virtual network/subnet.  For more information, see the [Select virtual network permissions](#perms) section below.

- Select a proper subnet in the virtual network for your Azure-SSIS IR to join. For more information, see the [Select a subnet](#subnet) section below.

Depending on your specific scenario, you can optionally configure the following:

- If you want to bring your own static public IP (BYOIP) addresses for the outbound traffic of your Azure-SSIS IR, see the [Configure static public IP addresses](#ip) section below.

- If you want to use your own domain name system (DNS) server in the virtual network, see the [Configure a custom DNS server](#dns) section below.

- If you want to use a network security group (NSG) to limit inbound/outbound traffic on the subnet, see the [Configure an NSG](#nsg) section below.

- If you want to use user-defined routes (UDRs) to audit/inspect outbound traffic, see the [Configure UDRs](#udr) section below.

- Make sure the virtual network's resource group (or the public IP addresses' resource group if you bring your own public IP addresses) can create and delete certain Azure network resources. For more information, see [Configure the relevant resource group](#rg). 

- If you customize your Azure-SSIS IR as described in the [Custom setup for Azure-SSIS IR](<../how_to_configure_azure_ssis_ir_custom_setup/_index.md>) article, our internal process to manage its nodes will consume private IP addresses from a predefined range of *172.16.0.0* to *172.31.255.255*. Consequently, please make sure that the private IP address ranges of your virtual and or on-premises networks don't collide with this range.

This diagram shows the required connections for your Azure-SSIS IR:

![Diagram that shows the required connections for your Azure-SSIS IR.](<../../_media/azure_ssis_ir_642f57.png>)

## Sections (read in order)

1. [Select virtual network permissions](<01_Select_virtual_network_permissions.md>)
2. [Select a subnet](<02_Select_a_subnet.md>)
3. [Configure static public IP addresses](<03_Configure_static_public_IP_address.md>)
4. [Configure a custom DNS server](<04_Configure_a_custom_DNS_server.md>)
5. [Configure an NSG](<05_Configure_an_NSG.md>)
6. [Configure UDRs](<06_Configure_UDRs.md>)
7. [Configure the relevant resource group](<07_Configure_the_relevant_resource_gr.md>)
8. [FAQ](<08_FAQ.md>)
9. [Related content](<09_Related_content.md>)
