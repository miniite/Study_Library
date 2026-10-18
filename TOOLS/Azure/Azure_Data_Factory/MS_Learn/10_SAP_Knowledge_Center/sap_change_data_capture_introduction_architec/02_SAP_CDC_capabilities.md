---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/10_SAP_Knowledge_Center/sap_change_data_capture_introduction_architec/02_SAP_CDC_capabilities"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/10_SAP_Knowledge_Center"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/sap-change-data-capture-introduction-architecture"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Overview and architecture of the SAP CDC capabilities - SAP CDC capabilities

[← Introduction + Data extraction needs](<01_Introduction_Data_extraction_needs.md>) · [How to use the SAP CDC capabilities →](<03_How_to_use_the_SAP_CDC_capabilitie.md>) · section 2/4 of [Overview and architecture of the SAP CDC capabilities](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn about the SAP change data capture (CDC) capabilities in Azure Data Factory and understand its architecture.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/sap-change-data-capture-introduction-architecture](https://learn.microsoft.com/en-us/azure/data-factory/sap-change-data-capture-introduction-architecture); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Microsoft customers indicate that they need a connector that can extract only the delta between two sets of data. In data, a *delta* is any change in a dataset that's the result of an update, insert, or deletion in the dataset. A delta extraction connector uses the [SAP change data capture (CDC) feature](https://help.sap.com/docs/SAP_DATA_SERVICES/ec06fadc50b64b6184f835e4f0e1f52f/1752bddf523c45f18ce305ac3bcd7e08.html?q=change%20data%20capture) that exists in most SAP systems to determine the delta in a dataset. The SAP CDC capabilities in Data Factory use the SAP Operational Data Provisioning (ODP) framework to replicate the delta in an SAP source dataset.

This article provides a high-level architecture of the SAP CDC capabilities in Azure Data Factory. Get more information about the SAP CDC capabilities:

- [Prerequisites and setup](<../sap_change_data_capture_prerequisites_configu.md>)
- [Set up a self-hosted integration runtime](<../sap_change_data_capture_shir_preparation.md>)
- [Set up a linked service and source dataset](<../sap_change_data_capture_prepare_linked_servic.md>)
- [Manage your solution](<../sap_change_data_capture_management.md>)
