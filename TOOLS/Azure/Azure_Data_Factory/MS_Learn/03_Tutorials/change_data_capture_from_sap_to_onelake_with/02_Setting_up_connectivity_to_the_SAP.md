---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/change_data_capture_from_sap_to_onelake_with/02_Setting_up_connectivity_to_the_SAP"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/change-data-capture-from-sap-to-onelake-with-azure-data-factory"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Change data capture from SAP to Microsoft Fabric OneLake with Azure Data Factory - Setting up connectivity to the SAP source system

[← Getting started](<01_Getting_started.md>) · [Configuring the service principal →](<03_Configuring_the_service_principal.md>) · section 2/5 of [Change data capture from SAP to Microsoft Fabric OneLake with Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - This tutorial describes how to use change data capture with SAP to import data to a Microsoft Fabric OneLake with Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/change-data-capture-from-sap-to-onelake-with-azure-data-factory](https://learn.microsoft.com/en-us/azure/data-factory/change-data-capture-from-sap-to-onelake-with-azure-data-factory); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To connect your SAP source system to ADF or Synapse with the SAP CDC connector, you need a self-hosted integration runtime. The installation procedure is described here: [Set up a self-hosted integration runtime for the SAP CDC connector](https://learn.microsoft.com/en-us/azure/data-factory/sap-change-data-capture-shir-preparation). For the self-hosted integration runtime to connect to the SAP source system via SAP’s RFC protocol, download and install the SAP .NET Connector as described here: [Download and install the SAP .NET connector](https://learn.microsoft.com/en-us/azure/data-factory/sap-change-data-capture-shir-preparation#download-and-install-the-sap-net-connector).

Next, create an SAP CDC linked service. Details can be found here: [Set up a linked service and dataset for the SAP CDC connector](https://learn.microsoft.com/en-us/azure/data-factory/sap-change-data-capture-prepare-linked-service-source-dataset). For this, you need the SAP system connection parameters (application/message server, instance number, client ID) and user credentials to connect to the SAP system. For details on the configuration required for this SAP user read this document: [Set up the SAP user](https://learn.microsoft.com/en-us/azure/data-factory/sap-change-data-capture-prerequisites-configuration#set-up-the-sap-user).

Creating an SAP CDC dataset as described in the document on linked service configuration is optional - mapping data flows offer a leaner option to define the dataset properties inline in the data flow itself. The pipeline template provided here uses such an inline dataset definition.

## Setting up ADLS Gen2 connectivity for staging

Before writing the change data from the SAP source system into the sink, it's staged into a folder in ADLS Gen2. From there, the mapping data flow runtime picks up the data and processes it according to the steps defined in the data flow. The data flow provided as part of the template merges the changes with the existing data in the sink table and thus give you an up-to-date copy of the source.

Setup of an ADLS Gen2 linked service is described here: [Create an Azure Data Lake Storage Gen2 linked service using UI](https://learn.microsoft.com/en-us/azure/data-factory/connector-azure-data-lake-storage#create-an-azure-data-lake-storage-gen2-linked-service-using-ui).

## Retrieving the Fabric workspace ID and Lakehouse object ID

To collect the required Fabric workspace ID and Lakehouse object ID in Microsoft Fabric, complete the following steps:

1. Navigate to your Lakehouse in Microsoft Fabric.

   ![Screenshot showing where to navigate to the Fabric Lakehouse.](<../../_media/navigate_to_fabric_lakehouse_ac892c.png>)

1. Once the Lakehouse experience opens in the browser, copy the browser URL. It has the following format:

   ``https://xxxxxx.powerbi.com/groups/``**&lt;workspace ID&gt;**``/lakehouses/``**&lt;lakehouse ID&gt;**

   Copy the **&lt;workspace ID&gt;** and **&lt;lakehouse ID&gt;** from the URL.
