---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/transform_data_synapse_notebook"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/transform-data-synapse-notebook"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transform data by running a Synapse Notebook

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-synapse-notebook)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to process or transform data by running a Synapse notebook in Azure Data Factory and Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/transform-data-synapse-notebook](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-synapse-notebook); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../../_media/yes_a05e1c.png>)Azure Data Factory ![](<../../_media/no_3f0268.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

The Azure Synapse Notebook Activity in a [pipeline](<../../04_Core_Concepts/concepts_pipelines_activities/_index.md>) runs a Synapse notebook in your Azure Synapse Analytics workspace. This article builds on the [data transformation activities](<../transform_data/_index.md>) article, which presents a general overview of data transformation and the supported transformation activities.

You can create an Azure Synapse Analytics notebook activity directly through the Azure Data Factory Studio user interface. For a step-by-step walkthrough of how to create a Synapse notebook activity using the user interface, you can refer to the following.

## Sections (read in order)

1. [Add a Notebook activity for Synapse to a pipeline with UI](<01_Add_a_Notebook_activity_for_Synaps.md>)
2. [Settings tab](<02_Settings_tab.md>)
3. [Azure Synapse Analytics Notebook activity definition](<03_Azure_Synapse_Analytics_Notebook_a.md>)
4. [Run another Synapse notebook](<04_Run_another_Synapse_notebook.md>)
