---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/change_data_capture_from_sap_to_onelake_with/01_Getting_started"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/change-data-capture-from-sap-to-onelake-with-azure-data-factory"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Change data capture from SAP to Microsoft Fabric OneLake with Azure Data Factory - Getting started

[← overview](<_index.md>) · [Setting up connectivity to the SAP source system →](<02_Setting_up_connectivity_to_the_SAP.md>) · section 1/5 of [Change data capture from SAP to Microsoft Fabric OneLake with Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - This tutorial describes how to use change data capture with SAP to import data to a Microsoft Fabric OneLake with Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/change-data-capture-from-sap-to-onelake-with-azure-data-factory](https://learn.microsoft.com/en-us/azure/data-factory/change-data-capture-from-sap-to-onelake-with-azure-data-factory); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To follow this article step-by-step in your own environment, you need the following resources:

- An Azure Data Factory or Synapse Analytics workspace.
- A Microsoft Fabric workspace with a Lakehouse.
- An SAP system that satisfies the requirements for ADF’s SAP CDC connector specified here. In our scenario, we use an SAP S/4HANA on-premises 2023 FPS00, but all up-to-date versions of SAP ECC, SAP BW, SAP BW/4HANA, etc. are supported as well.
- A self-hosted integration runtime (SHIR) with a current version of the SAP .NET Connector installed.

In order to concentrate on the connectivity part, here’s a pipeline template that covers the most straightforward scenario of extracting change data using the SAP CDC connector and merging it with a Fabric Lakehouse table without any further transformations: https://github.com/ukchrist/ADF-SAP-data-flows/blob/main/p_SAPtoFabric.zip. If you’re familiar with ADF mapping dataflows and SAP CDC, you can set up a scenario from scratch by yourself and skip to the following configuration of the Lakehouse linked service.

To make use of the template, the following steps are required:

1. Create three linked services to connect to the SAP source, the staging folder, and the Fabric Lakehouse.
1. Import the template into your ADF or Synapse workspace.
1. Configure the template with a source object from your SAP system and a sink table.
