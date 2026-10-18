---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/10_SAP_Knowledge_Center/industry_sap_connectors"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/10_SAP_Knowledge_Center"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/industry-sap-connectors"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# SAP connectors overview

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/industry-sap-connectors)

<!-- explainer:start -->
> **From Microsoft Learn** - Overview of the SAP Connectors
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/industry-sap-connectors](https://learn.microsoft.com/en-us/azure/data-factory/industry-sap-connectors); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

Azure Data Factory and Azure Synapse Analytics pipelines provide several SAP connectors to support a wide variety of data extraction scenarios from SAP.

>**Tip**
>To learn about overall support for the SAP data integration scenario, see [SAP data integration whitepaper](https://github.com/Azure/Azure-DataFactory/blob/master/whitepaper/SAP%20Data%20Integration%20using%20Azure%20Data%20Factory.pdf) with detailed introduction on each SAP connector, comparison and guidance.

The following table shows the SAP connectors and in which activity scenarios they're supported as well as notes section for supported version information or other notes.

| Data store                                                   | [Copy activity](<../05_Connectors_and_Data_Movement/copy_activity_overview/_index.md>)  (source/sink) | [Mapping Data Flow](<../07_Mapping_Data_Flows_and_Transforms/concepts_data_flow_overview.md>) (source/sink) | [Lookup Activity](<../06_Control_Flow_Parameters_and_Triggers/control_flow_lookup_activity/_index.md>) | Notes |
| :----------------------------------------------------------- | :----------------------------------------------------------- | :----------------------------------------------------------- | :----------------------------------------------------------- | ------------------------------------------------------------ |
|[SAP Business Warehouse Open Hub](<../05_Connectors_and_Data_Movement/connector_sap_business_warehouse_open_hub/_index.md>) | ✓/−                                                          |                                                              | ✓                                                            | SAP Business Warehouse version 7.01 or higher. This connector doesn't support SAP BW/4HANA.                                                             | 
|[SAP Business Warehouse via MDX](<../05_Connectors_and_Data_Movement/connector_sap_business_warehouse/_index.md>)| ✓/−                                                          |                                                              | ✓                                                            | SAP Business Warehouse version 7.x.                                                             | 
| [SAP CDC](<../05_Connectors_and_Data_Movement/connector_sap_change_data_capture/_index.md>) |                                                           |  ✓/-                                                            |                                                             | Can connect to all SAP releases supporting SAP Operational Data Provisioning (ODP). You can use the connector with most SAP ECC and SAP BW releases, as well as SAP S/4HANA, SAP BW/4HANA and SAP Landscape Transformation Replication Server (SLT). Regarding prerequisites for the SAP source system, follow [SAP system requirements](<sap_change_data_capture_prerequisites_configu.md#verify-sap-system-requirements>). For details on the connector, follow [Overview and architecture of the SAP CDC capabilities](<sap_change_data_capture_introduction_architec/_index.md>)                                                              |
| [SAP Cloud for Customer (C4C)](<../05_Connectors_and_Data_Movement/connector_sap_cloud_for_customer/_index.md>) | ✓/✓                                                          |                                                              | ✓                                                            | SAP Cloud for Customer including the SAP Cloud for Sales, SAP Cloud for Service, and SAP Cloud for Social Engagement solutions.                                                             |
| [SAP ECC](<../05_Connectors_and_Data_Movement/connector_sap_ecc/_index.md>)     | ✓/−                                                          |                                                              | ✓                                                            | SAP ECC on SAP NetWeaver version 7.0 and later.                                                             |
| [SAP HANA](<../05_Connectors_and_Data_Movement/connector_sap_hana/_index.md>)   | ✓/✓                                                          |                                                              | ✓                                                            | Any version of SAP HANA database                                                             | 
| [SAP Table](<../05_Connectors_and_Data_Movement/connector_sap_table/_index.md>) | ✓/−                                                          |                                                              | ✓                                                            | SAP ERP Central Component (SAP ECC) version 7.01 or later. SAP Business Warehouse (SAP BW) version 7.01 or later. SAP S/4HANA. Other products in SAP Business Suite version 7.01 or later.                                                             |
