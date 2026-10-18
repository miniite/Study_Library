---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/04_Core_Concepts/concepts_datasets_linked_services/02_Create_a_dataset_with_UI"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/04_Core_Concepts"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/concepts-datasets-linked-services"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Datasets in Azure Data Factory and Azure Synapse Analytics - Create a dataset with UI

[← Overview](<01_Overview.md>) · [Dataset JSON →](<03_Dataset_JSON.md>) · section 2/5 of [Datasets in Azure Data Factory and Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn about datasets in Azure Data Factory and Azure Synapse Analytics pipelines. Datasets represent input/output data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/concepts-datasets-linked-services](https://learn.microsoft.com/en-us/azure/data-factory/concepts-datasets-linked-services); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Azure Data Factory**

To create a dataset with the Azure Data Factory Studio, select the Author tab (with the pencil icon), and then the plus sign icon, to choose **Dataset**.

![Shows the Author tab of the Azure Data Factory Studio with the new dataset button selected.](<../../_media/create_dataset_38b9d7.png>)

You’ll see the new dataset window to choose any of the connectors available in Azure Data Factory, to set up an existing or new linked service.

![Shows the new dataset window where you can choose the type of linked service to any of the supported data factory connectors.](<../../_media/choose_dataset_source_da0c12.png>)

Next you’ll be prompted to choose the dataset format.

![Shows the dataset format window allowing you to choose a format for the new dataset.](<../../_media/choose_dataset_format_4ac4cc.png>)

Finally, you can choose an existing linked service of the type you selected for the dataset, or create a new one if one isn’t already defined.

![Shows the set properties window where you can choose an existing dataset of the type selected previously, or create a new one.](<../../_media/choose_or_define_linked_service_1cdee9.png>)

Once you create the dataset, you can use it within any pipelines in the Azure Data Factory.

**Synapse Analytics**

To create a dataset with the Synapse Studio, select the Data tab, and then the plus sign icon, to choose **Integration dataset**.

![Shows the Author tab of Synapse Studio with the new integration dataset button selected.](<../../_media/create_dataset_synapse_b571a9.png>)

You’ll see the new integration dataset window to choose any of the connectors available in Azure Synapse, to set up an existing or new linked service.

![Shows the new integration dataset window where you can choose the type of linked service to any of the supported Azure Synapse connectors.](<../../_media/choose_dataset_source_synapse_8fbdb1.png>)

Next you’ll be prompted to choose the dataset format.

![Shows the dataset format window allowing you to choose a format for the new dataset.](<../../_media/choose_dataset_format_4ac4cc.png>)

Finally, you can choose an existing linked service of the type you selected for the dataset, or create a new one if one isn’t already defined.

![Shows the set properties window where you can choose an existing dataset of the type selected previously, or create a new one.](<../../_media/choose_or_define_linked_service_1cdee9.png>)

Once you create the dataset, you can use it within any pipelines within the Synapse workspace.

---
