---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/quickstart_create_data_factory_python"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-python"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Create a data factory and pipeline using Python

**Learn page, split into 8 sections** · `quickstart` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-python)

<!-- explainer:start -->
> **From Microsoft Learn** - Use a data factory to copy data from one location in Azure Blob storage to another location.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-python](https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-python); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/no_3f0268.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

In this quickstart, you create a data factory by using Python. The pipeline in this data factory copies data from one folder to another folder in Azure Blob storage.

Azure Data Factory is a cloud-based data integration service that allows you to create data-driven workflows for orchestrating and automating data movement and data transformation. Using Azure Data Factory, you can create and schedule data-driven workflows, called pipelines.

Pipelines can ingest data from disparate data stores. Pipelines process or transform data by using compute services such as Azure HDInsight Hadoop, Spark, Azure Data Lake Analytics, and Azure Machine Learning. Pipelines publish output data to data stores such as Azure Synapse Analytics for business intelligence (BI) applications.

## Sections (read in order)

1. [Prerequisites](<01_Prerequisites.md>)
2. [Install the Python package](<02_Install_the_Python_package.md>)
3. [Create a data factory client](<03_Create_a_data_factory_client.md>)
4. [Create a linked service](<04_Create_a_linked_service.md>)
5. [Create datasets](<05_Create_datasets.md>)
6. [Create a pipeline](<06_Create_a_pipeline.md>)
7. [Full script](<07_Full_script.md>)
8. [Run the code](<08_Run_the_code.md>)
