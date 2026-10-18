---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/change_data_capture_from_sap_to_onelake_with"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/change-data-capture-from-sap-to-onelake-with-azure-data-factory"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Change data capture from SAP to Microsoft Fabric OneLake with Azure Data Factory

**Learn page, split into 5 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/change-data-capture-from-sap-to-onelake-with-azure-data-factory)

<!-- explainer:start -->
> **From Microsoft Learn** - This tutorial describes how to use change data capture with SAP to import data to a Microsoft Fabric OneLake with Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/change-data-capture-from-sap-to-onelake-with-azure-data-factory](https://learn.microsoft.com/en-us/azure/data-factory/change-data-capture-from-sap-to-onelake-with-azure-data-factory); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Data Factory (ADF) and Azure Synapse Analytics come with the SAP change data capture (CDC) connector (for an introduction see [Overview and architecture of the SAP CDC capabilities](https://learn.microsoft.com/en-us/azure/data-factory/sap-change-data-capture-introduction-architecture) or [General availability of SAP CDC capabilities for Azure Data Factory and Azure Synapse Analytics](https://techcommunity.microsoft.com/t5/azure-data-factory-blog/general-availability-of-sap-cdc-capabilities-for-azure-data/ba-p/3650246)), which provides built-in change data capture capabilities covering various SAP sources. Many customers use this connector to establish a change data feed from SAP into Delta tables in ADLS Gen2, which is a great storage option for the inbound (also referred to as _bronze_) layer in a Lakehouse architecture.

This article describes how to use the SAP CDC connector to create your inbound layer directly in Microsoft Fabric OneLake using ADF or Synapse.

The two scenarios are similar in setup, with the main difference being the sink configuration. In fact, as the following diagram suggests, you can simply clone a dataflow writing into Delta tables in Azure Data Lake Storage (ADLS) Gen2, change the sink configuration according to this document, and you’re ready to go.

If you plan to migrate your SAP data from ADLS Gen2 into Microsoft Fabric, you can even redirect an existing CDC dataflow from ADLS Gen2 to OneLake by adjusting the sink configuration. After changing the sink, you can resume the original CDC process, allowing you to seamlessly migrate to Fabric without a cumbersome reinitialization.

![Diagram of the architecture for SAP change data capture to OneLake using Azure Data Factory.](<../../_media/architecture_diagram_ceed03.png>)

## Sections (read in order)

1. [Getting started](<01_Getting_started.md>)
2. [Setting up connectivity to the SAP source system](<02_Setting_up_connectivity_to_the_SAP.md>)
3. [Configuring the service principal](<03_Configuring_the_service_principal.md>)
4. [Create the Lakehouse linked service in ADF or Synapse](<04_Create_the_Lakehouse_linked_servic.md>)
5. [Configuring the pipeline template](<05_Configuring_the_pipeline_template.md>)
