---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/10_SAP_Knowledge_Center/sap_change_data_capture_introduction_architec/04_The_SAP_CDC_architecture"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/10_SAP_Knowledge_Center"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/sap-change-data-capture-introduction-architecture"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Overview and architecture of the SAP CDC capabilities - The SAP CDC architecture

[← How to use the SAP CDC capabilities](<03_How_to_use_the_SAP_CDC_capabilitie.md>) · [overview ↑](<_index.md>) · section 4/4 of [Overview and architecture of the SAP CDC capabilities](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn about the SAP change data capture (CDC) capabilities in Azure Data Factory and understand its architecture.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/sap-change-data-capture-introduction-architecture](https://learn.microsoft.com/en-us/azure/data-factory/sap-change-data-capture-introduction-architecture); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The SAP CDC solution in Azure Data Factory is a connector between SAP and Azure. The SAP side includes the SAP ODP connector that invokes the ODP API over standard Remote Function Call (RFC) modules to extract full and delta raw SAP data.

The Azure side includes the mapping data flow that can transform and load the SAP data into any data sink supported by mapping data flows. Some of these options are storage destinations like Azure Data Lake Storage Gen2 or databases like Azure SQL Database or Azure Synapse Analytics. The mapping data flow activity also can load the results in Data Lake Storage Gen2 in delta format. You can use the Delta Lake Time Travel feature to produce snapshots of SAP data for a specific period. You can run your pipeline and mapping data flows frequently by using a Data Factory tumbling window trigger to replicate SAP data in Azure with low latency and without using watermarking.

![Diagram of the architecture of the SAP CDC solution.](<../../_media/sap_cdc_architecture_diagram_123f8e.png>)

To get started, create an SAP CDC linked service, an SAP CDC source dataset, and a pipeline with a mapping data flow activity in which you use the SAP CDC source dataset. To extract the data from SAP, a self-hosted integration runtime is required that you install on an on-premises computer or on a virtual machine (VM) that has a line of sight to your SAP source systems or your SLT server. The mapping data flow activity runs on a serverless Azure Databricks or Apache Spark cluster, or on an Azure integration runtime. A staging storage is required to be configured in mapping data flow activity to make your self-hosted integration runtime work seamlessly with mapping data flow integration runtime.

The SAP CDC connector uses the SAP ODP framework to extract various data source types, including:

- SAP extractors, originally built to extract data from SAP ECC and load it into SAP BW
- ABAP CDS views, the new data extraction standard for SAP S/4HANA
- InfoProviders and InfoObjects datasets in SAP BW and SAP BW/4HANA
- SAP application tables, when you use an SAP LT replication server (SLT) as a proxy

In this process, the SAP data sources are *providers*. The providers run on SAP systems to produce either full or incremental data in an operational delta queue (ODQ). The mapping data flow source is a *subscriber* of the ODQ.

![Diagram of the architecture of the SAP ODP framework through a self-hosted integration runtime.](<../../_media/sap_cdc_shir_architecture_diagram_6cb296.png>)

Because ODP completely decouples providers from subscribers, any SAP documentation that offers provider configurations are applicable to Data Factory as a subscriber. For more information about ODP, see [Introduction to operational data provisioning](https://learning.sap.com/courses/upgrading-your-sap-bw-skills-to-sap-bw-4hana).

## Related content

[Prerequisites and setup for the SAP CDC solution](<../sap_change_data_capture_prerequisites_configu.md>)
