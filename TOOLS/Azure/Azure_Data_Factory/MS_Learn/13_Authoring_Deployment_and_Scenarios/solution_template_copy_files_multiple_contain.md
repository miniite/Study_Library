---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/solution_template_copy_files_multiple_contain"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/solution-template-copy-files-multiple-containers"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy multiple folders with Azure Data Factory

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/solution-template-copy-files-multiple-containers)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use a solution template to copy files from multiple containers by using Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/solution-template-copy-files-multiple-containers](https://learn.microsoft.com/en-us/azure/data-factory/solution-template-copy-files-multiple-containers); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

This article describes a solution template that you can use multiple copy activities to copy containers or folders between file-based stores, where each copy activity is supposed to copy single container or folder. 

> **Note**
> If you want to copy files from a single container, it's more efficient to use the [Copy Data Tool](<../05_Connectors_and_Data_Movement/copy_data_tool/_index.md>) to create a pipeline with a single copy activity. The template in this article is more than you need for that simple scenario.

## About this solution template

This template enumerates the folders from a given parent folder on your source storage store. It then copies each of the folders to the destination store.

The template contains three activities:
- **GetMetadata** scans your source storage store and gets the subfolder list from a given parent folder.
- **ForEach** gets the subfolder list from the **GetMetadata** activity and then iterates over the list and passes each folder to the Copy activity.
- **Copy** copies each folder from the source storage store to the destination store.

The template defines the following parameters:
- *SourceFileFolder* is part the parent folder path of your data source store: *SourceFileFolder/SourceFileDirectory*, where you can get a list of the subfolders. 
- *SourceFileDirectory* is part the parent folder path of your data source store: *SourceFileFolder/SourceFileDirectory*, where you can get a list of the subfolders. 
- *DestinationFileFolder* is part the parent folder path: *DestinationFileFolder/DestinationFileDirectory* where the files will be copied to your destination store. 
- *DestinationFileDirectory* is part the parent folder path: *DestinationFileFolder/DestinationFileDirectory* where the files will be copied to your destination store. 

If you want to copy multiple containers under root folders between storage stores, you can input all four parameters as */*. By doing so, you will replicate everything between storage stores.

## How to use this solution template

1. Go to the **Copy multiple files containers between File Stores** template. Create a **New** connection to your source storage store. The source storage store is where you want to copy files from multiple containers from.

    ![Create a new connection to the source](<../_media/copy_files_multiple_containers_image_1_a94eff.png>)

2. Create a **New** connection to your destination storage store.

    ![Create a new connection to the destination](<../_media/copy_files_multiple_containers_image_2_5927dc.png>)

3. Select **Use this template**.

    ![Use this template](<../_media/copy_files_multiple_containers_image_3_e44b12.png>)
	
4. You'll see the pipeline, as in the following example:

    ![Show the pipeline](<../_media/copy_files_multiple_containers_image_4_7a7000.png>)

5. Select **Debug**, enter the **Parameters**, and then select **Finish**.

    ![Run the pipeline](<../_media/copy_files_multiple_containers_image_5_456cbd.png>)

6. Review the result.

    ![Review the result](<../_media/copy_files_multiple_containers_image_6_2e22fd.png>)

## Related content

- [Bulk copy from a database by using a control table with Azure Data Factory](<solution_template_bulk_copy_with_control_tabl.md>)

- [Copy files from multiple containers with Azure Data Factory](<solution_template_copy_files_multiple_contain.md>)
