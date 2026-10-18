---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement/connector_sap_business_warehouse_open_hub/04_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/05_Connectors_and_Data_Movement"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/connector-sap-business-warehouse-open-hub"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from SAP Business Warehouse via Open Hub using Azure Data Factory or Synapse Analytics - Prerequisites

[← Delta extraction flow](<03_Delta_extraction_flow.md>) · [Getting started →](<05_Getting_started.md>) · section 4/8 of [Copy data from SAP Business Warehouse via Open Hub using Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Learn how to copy data from SAP Business Warehouse (BW) via Open Hub to supported sink data stores by using a copy activity in an Azure Data Factory or Synapse Analytics pipeline.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/connector-sap-business-warehouse-open-hub](https://learn.microsoft.com/en-us/azure/data-factory/connector-sap-business-warehouse-open-hub); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To use this SAP Business Warehouse Open Hub connector, you need to:

- Set up a Self-hosted Integration Runtime with version 3.13 or above. See [Self-hosted Integration Runtime](<../../08_Integration_Runtime_and_SSIS/create_self_hosted_integration_runtime/_index.md>) article for details.

- Download the **64-bit [SAP .NET Connector 3.0](https://support.sap.com/en/product/connectors/msnet.html)** from SAP's website, and install it on the Self-hosted IR machine. When installing, in the optional setup steps window, make sure you select the **Install Assemblies to GAC** option as shown in the following image. 

    ![Install SAP .NET Connector](<../../_media/install_sap_dotnet_connector_8ff04c.png>)

- SAP user being used in the BW connector needs to have following permissions: 

    - Authorization for RFC and SAP BW. 
    - Permissions to the “Execute” Activity of Authorization Object “S_SDSAUTH”.

- Create SAP Open Hub Destination type as **Database Table** with "Technical Key" option checked.  It's also recommended to leave the Deleting Data from Table as unchecked although it's not required. Use the DTP (directly execute or integrate into existing process chain) to land data from source object (such as cube) you have chosen to the open hub destination table.
