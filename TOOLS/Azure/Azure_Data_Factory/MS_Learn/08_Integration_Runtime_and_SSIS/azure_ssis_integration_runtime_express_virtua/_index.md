---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/azure_ssis_integration_runtime_express_virtua"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/azure-ssis-integration-runtime-express-virtual-network-injection"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Express virtual network injection method

**Learn page, split into 5 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/azure-ssis-integration-runtime-express-virtual-network-injection)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure a virtual network for express injection of Azure-SSIS integration runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/azure-ssis-integration-runtime-express-virtual-network-injection](https://learn.microsoft.com/en-us/azure/data-factory/azure-ssis-integration-runtime-express-virtual-network-injection); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).
> **Note**
> Express virtual network injection feature isn't supported for SSIS integration runtime in below regions yet:
>
>- China North 2 or China East 2

When you use SQL Server Integration Services (SSIS) in Azure Data Factory (ADF) or Synapse Pipelines, there are two methods for you to join your Azure-SSIS integration runtime (IR) to a virtual network: standard and express. If you use the express method, you need to configure your virtual network to meet these requirements: 

- Make sure that *Microsoft.Batch* is a registered resource provider in Azure subscription that has the virtual network for your Azure-SSIS IR to join. For detailed instructions, see the [Register Azure Batch as a resource provider](<../azure_ssis_integration_runtime_virtual_networ/_index.md>) section.

- Make sure that there's no resource lock in your virtual network.

- Select a proper subnet in the virtual network for your Azure-SSIS IR to join. For more information, see the [Select a subnet](#subnet) section that follows.

- Make sure that the user creating Azure-SSIS IR is granted the necessary role-based access control (RBAC) permissions to join the virtual network/subnet.  For more information, see the [Select virtual network permissions](#perms) section that follows.

Depending on your specific scenario, you can optionally configure the following settings:

- If you want to use a static public IP address for the outbound traffic of your Azure-SSIS IR, see the [Configure a static public IP address](#ip) section that follows.

- If you want to use your own domain name system (DNS) server in the virtual network, see the [Configure a custom DNS server](#dns) section that follows.

- If you want to use a network security group (NSG) to limit outbound traffic on the subnet, see the [Configure an NSG](#nsg) section that follows.

- If you want to use user-defined routes (UDRs) to audit/inspect outbound traffic, see the [Configure UDRs](#udr) section that follows.

This diagram shows the required connections for your Azure-SSIS IR:

![Diagram that shows the required connections for your Azure-SSIS IR in express virtual network injection.](<../../_media/azure_ssis_ir_express_837777.png>)

## Sections (read in order)

1. [Select a subnet](<01_Select_a_subnet.md>)
2. [Configure a custom DNS server](<02_Configure_a_custom_DNS_server.md>)
3. [Configure an NSG](<03_Configure_an_NSG.md>)
4. [Configure UDRs](<04_Configure_UDRs.md>)
5. [Related content](<05_Related_content.md>)
