---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/create_self_hosted_integration_runtime"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/create-self-hosted-integration-runtime"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and configure a self-hosted integration runtime

**Learn page, split into 11 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/create-self-hosted-integration-runtime)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to create a self-hosted integration runtime in Azure Data Factory and Azure Synapse Analytics, which lets pipelines access data stores in a private network.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/create-self-hosted-integration-runtime](https://learn.microsoft.com/en-us/azure/data-factory/create-self-hosted-integration-runtime); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

The [integration runtime (IR)](<../concepts_integration_runtime/_index.md>) is the compute infrastructure that Azure Data Factory and Synapse pipelines use to provide data-integration capabilities across different network environments.

A self-hosted integration runtime provides these capabilities between a cloud data store and a data store in a private network, for example an on-premises network or an Azure virtual network. This article describes how you can create and configure a self-hosted IR on a machine inside your private network, so you can connect your data source to your data integration resources.

## Sections (read in order)

1. [Considerations for using a self-hosted IR](<01_Considerations_for_using_a_self_ho.md>)
2. [Command flow and data flow](<02_Command_flow_and_data_flow.md>)
3. [Prerequisites](<03_Prerequisites.md>)
4. [Set up a self-hosted integration runtime](<04_Set_up_a_self_hosted_integration_r.md>)
5. [Install and register a self-hosted IR from Microsoft Download Center](<05_Install_and_register_a_self_hosted.md>)
6. [Service account for self-hosted integration runtime](<06_Service_account_for_self_hosted_in.md>)
7. [High availability and scalability](<07_High_availability_and_scalability.md>)
8. [Proxy server considerations](<08_Proxy_server_considerations.md>)
9. [Ports and firewalls](<09_Ports_and_firewalls.md>)
10. [Store credentials](<10_Store_credentials.md>)
11. [Installation best practices](<11_Installation_best_practices.md>)
