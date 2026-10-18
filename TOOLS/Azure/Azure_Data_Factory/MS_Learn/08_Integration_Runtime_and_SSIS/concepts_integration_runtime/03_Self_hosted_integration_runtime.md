---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/concepts_integration_runtime/03_Self_hosted_integration_runtime"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/concepts-integration-runtime"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Integration runtime in Azure Data Factory - Self-hosted integration runtime

[← Azure integration runtime](<02_Azure_integration_runtime.md>) · [Azure-SSIS integration runtime →](<04_Azure_SSIS_integration_runtime.md>) · section 3/6 of [Integration runtime in Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn about the integration runtime in Azure Data Factory and Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/concepts-integration-runtime](https://learn.microsoft.com/en-us/azure/data-factory/concepts-integration-runtime); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A self-hosted IR is capable of:

- Running copy activity between a cloud data store and a data store in a private network.
- Dispatching the following transform activities against compute resources in on-premises or Azure Virtual Network: 
  - Azure Function activity
  - Custom activity (runs on Azure Batch)
  - Get Metadata activity
  - HDInsight Hive activity (BYOC-Bring Your Own Cluster)
  - HDInsight Pig activity (BYOC)
  - HDInsight MapReduce activity (BYOC)
  - HDInsight Spark activity (BYOC)
  - HDInsight Streaming activity (BYOC)
  - Lookup activity
  - Machine Learning Studio (classic) Batch Execution activity
  - Machine Learning Studio (classic) Update Resource activity
  - Machine Learning Execute Pipeline activity
  - Stored Procedure activity
  - Validation activity
  - Web activity

> **Note**
> Use self-hosted integration runtime to support data stores that require a bring-your-own driver, such as SAP HANA and MySQL. For more information, see [supported data stores](<../../05_Connectors_and_Data_Movement/copy_activity_overview/01_Supported_data_stores_and_formats.md#supported-data-stores-and-formats>).

> **Note**
> The Java Runtime Environment (JRE) is a dependency of the self-hosted IR. Make sure you have the JRE installed on the same host.

### Self-hosted IR network environment

If you want to perform data integration securely in a private network environment that doesn't have a direct line-of-sight from the public cloud environment, you can install a self-hosted IR in your on-premises environment behind a firewall, or inside a virtual private network. The self-hosted integration runtime only makes outbound HTTP-based connections to the internet.

### Self-hosted IR compute resource and scaling

Install a Self-hosted IR on an on-premises machine or a virtual machine inside a private network. Currently, the self-hosted IR is only supported on a Windows operating system. 
For high availability and scalability, you can scale out the self-hosted IR by associating the logical instance with multiple on-premises machines in active-active mode. For more information, see the article on [how to create and configure a self-hosted IR](<../create_self_hosted_integration_runtime/_index.md>) for details.
