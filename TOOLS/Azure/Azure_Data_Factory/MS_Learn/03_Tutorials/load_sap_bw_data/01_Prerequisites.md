---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/load_sap_bw_data/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/load-sap-bw-data"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from SAP Business Warehouse with Azure Data Factory or Synapse Analytics - Prerequisites

[← overview](<_index.md>) · [Do a full copy from SAP BW Open Hub →](<02_Do_a_full_copy_from_SAP_BW_Open_Hu.md>) · section 1/4 of [Copy data from SAP Business Warehouse with Azure Data Factory or Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Copy data from SAP Business Warehouse (BW) with Azure Data Factory or Synapse Analytics
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/load-sap-bw-data](https://learn.microsoft.com/en-us/azure/data-factory/load-sap-bw-data); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Azure Data Factory or Synapse workspace**: If you don't have one, follow the steps to [create a data factory](https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-portal#create-a-data-factory) or [create a Synapse workspace](https://learn.microsoft.com/en-us/azure/data-factory/../synapse-analytics/quickstart-create-workspace).

- **SAP BW Open Hub Destination (OHD) with destination type "Database Table"**: To create an OHD or to check that your OHD is configured correctly for integration with the service, see the [SAP BW Open Hub Destination configurations](#sap-bw-open-hub-destination-configurations) section of this article.

- **The SAP BW user needs the following permissions**:

  - Authorization for Remote Function Calls (RFC) and SAP BW.
  - Permissions to the “Execute” activity of the **S_SDSAUTH** authorization object.

- **A [self-hosted integration runtime (IR)](<../../08_Integration_Runtime_and_SSIS/concepts_integration_runtime/03_Self_hosted_integration_runtime.md#self-hosted-integration-runtime>) with SAP .NET connector 3.0**. Follow these setup steps:

  1. Install and register the self-hosted integration runtime, version 3.13 or later. (This process is described later in this article.)

  2. Download the [64-bit SAP Connector for Microsoft .NET 3.0](https://support.sap.com/en/product/connectors/msnet.html) from SAP's website, and install it on the same computer as the self-hosted IR. During installation, make sure that you select **Install Assemblies to GAC** in the **Optional setup steps** dialog box, as the following image shows:

     ![Set up SAP .NET Connector dialog box](<../../_media/install_sap_dotnet_connector_8ff04c.png>)
