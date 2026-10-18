---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/how_to_discover_explore_purview_data"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/how-to-discover-explore-purview-data"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Discover and explore data in ADF using Microsoft Purview

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/how-to-discover-explore-purview-data)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to discover, explore data in Azure Data Factory using Microsoft Purview
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/how-to-discover-explore-purview-data](https://learn.microsoft.com/en-us/azure/data-factory/how-to-discover-explore-purview-data); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/no_3f0268.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

In this article, you will register a Microsoft Purview Account to a Data Factory. That connection allows you to discover Microsoft Purview assets and interact with them through ADF capabilities. 

You can perform the following tasks in ADF: 
- Use the search box at the top to find Microsoft Purview assets based on keywords 
- Understand the data based on metadata, lineage, annotations 
- Connect those data to your data factory with linked services or datasets 

## Prerequisites 

- [Microsoft Purview account](https://learn.microsoft.com/en-us/azure/data-factory/../purview/create-catalog-portal) 
- [Data Factory](https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-portal) 
- [Connect a Microsoft Purview Account into Data Factory](<connect_data_factory_to_azure_purview.md>) 

## Using Microsoft Purview in Data Factory 

The use Microsoft Purview in Data Factory requires you to have access to that Microsoft Purview account. Data Factory passes-through your Microsoft Purview permission. As an example, if you have a curator permission role, you will be able to edit metadata scanned by Microsoft Purview. 

### Data discovery: search datasets 

To discover data registered and scanned by Microsoft Purview, you can use the Search bar at the top center of Data Factory portal. Make sure that you select Microsoft Purview to search for all of your organization data. 

![Screenshot for performing over datasets.](<../_media/search_dataset_60701e.png>)

### Actions that you can perform over datasets with Data Factory resources 
You can directly create Linked Service, Dataset, or dataflow over the data you search by Microsoft Purview.

![Screenshot that shows how you can directly create Linked Service, Dataset, or dataflow over the data you search by Microsoft Purview.](<../_media/actions_over_purview_data_b54d28.png>)

##  Next steps 

[Tutorial: Push Data Factory lineage data to Microsoft Purview](https://learn.microsoft.com/en-us/azure/data-factory/turorial-push-lineage-to-purview)

[Connect a Microsoft Purview Account into Data Factory](<connect_data_factory_to_azure_purview.md>) 

[How to Search Data in Microsoft Purview Data Catalog](https://learn.microsoft.com/en-us/azure/data-factory/../purview/how-to-search-catalog)
