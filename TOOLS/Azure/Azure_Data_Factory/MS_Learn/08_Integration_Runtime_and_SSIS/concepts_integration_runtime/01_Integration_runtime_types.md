---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/concepts_integration_runtime/01_Integration_runtime_types"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/concepts-integration-runtime"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Integration runtime in Azure Data Factory - Integration runtime types

[← overview](<_index.md>) · [Azure integration runtime →](<02_Azure_integration_runtime.md>) · section 1/6 of [Integration runtime in Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Learn about the integration runtime in Azure Data Factory and Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/concepts-integration-runtime](https://learn.microsoft.com/en-us/azure/data-factory/concepts-integration-runtime); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Data Factory offers three types of integration runtime (IR), and you should choose the type that best serves your data integration capabilities and network environment requirements. The three types of IR are:

- Azure
- Self-hosted
- Azure-SSIS

> **Note**
> Synapse pipelines currently only support Azure or self-hosted integration runtimes.

The following table describes the capabilities and network support for each of the integration runtime types:

IR type | Public Network Support | Private Link Support | 
------- | -------------- | --------------- | 
Azure | Data Flow<br />Data movement<br />Activity dispatch | Data Flow<br />Data movement<br />Activity dispatch |
Self-hosted | Data movement<br />Activity dispatch | Data movement<br />Activity dispatch | 
Azure-SSIS | SSIS package execution | SSIS package execution | 

> **Note**
> Outbound controls vary by service for Azure IR. In Synapse, workspaces have options to limit outbound traffic from the [managed virtual network](https://learn.microsoft.com/en-us/azure/data-factory/../synapse-analytics/security/synapse-workspace-managed-vnet) when you use Azure IR. In Data Factory, all ports are opened for [outbound communications](<../../12_Security/managed_virtual_network_private_endpoint/06_Outbound_connection.md#outbound-communications-through-public-endpoint-from-a-data-factory-managed-virtual-network>) when you use Azure IR. Azure-SSIS IR can be integrated with your virtual network to provide [outbound communications](<../azure_ssis_integration_runtime_standard_virtu/_index.md>) controls.
