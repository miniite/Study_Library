---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/load_sap_bw_data"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/load-sap-bw-data"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from SAP Business Warehouse with Azure Data Factory or Synapse Analytics

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/load-sap-bw-data)

<!-- explainer:start -->
> **From Microsoft Learn** - Copy data from SAP Business Warehouse (BW) with Azure Data Factory or Synapse Analytics
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/load-sap-bw-data](https://learn.microsoft.com/en-us/azure/data-factory/load-sap-bw-data); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

This article shows how to use Azure Data Factory or Synapse Analytics pipelines to copy data from SAP Business Warehouse (BW) via Open Hub to Azure Data Lake Storage Gen2. You can use a similar process to copy data to other [supported sink data stores](<../../05_Connectors_and_Data_Movement/copy_activity_overview/01_Supported_data_stores_and_formats.md#supported-data-stores-and-formats>).

> **Tip**
> For general information about copying data from SAP BW, including SAP BW Open Hub integration and delta extraction flow, see [Copy data from SAP Business Warehouse via Open Hub by using Azure Data Factory](<../../05_Connectors_and_Data_Movement/connector_sap_business_warehouse_open_hub/_index.md>).

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [Do a full copy from SAP BW Open Hub](<02_Do_a_full_copy_from_SAP_BW_Open_Hu.md>)
3. [Incremental copy from SAP BW Open Hub](<03_Incremental_copy_from_SAP_BW_Open.md>)
4. [SAP BW Open Hub Destination configurations](<04_SAP_BW_Open_Hub_Destination_config.md>)
