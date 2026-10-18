---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/02_Quickstarts/data_flow_create"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/02_Quickstarts"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-flow-create"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Create a mapping data flow in Azure Data Factory and Azure Synapse Analytics

**Learn page** · `quickstart` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-create)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to create a mapping data flow in Azure Data Factory and Azure Synapse Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-flow-create](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-create); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

Data flows are available in both Azure Data Factory pipelines and Azure Synapse Analytics pipelines. This article applies to mapping data flows. If you're new to transformations, refer to the introductory article [Transform data using mapping data flows](<../03_Tutorials/tutorial_data_flow/_index.md>).

> **Tip**
>  To create a dataflow in Microsoft Fabric, see [Quickstart: Create your first Dataflow Gen2 to get and transform data](https://learn.microsoft.com/en-us/fabric/data-factory/create-first-dataflow-gen2).

A mapping data flow provides a way to transform data at scale without any coding required. You can design a data transformation job in the data flow designer by constructing a series of transformations. Start with any number of source transformations, followed by data transformation steps. Then, complete your data flow with a sink to land your results in a destination.

## Steps to create a new data flow

**Azure Data Factory**

1. [Create a new V2 data factory by using the Azure portal](https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory-portal).

1. In the portal, go to your data factory. Select **Overview**, and then select the **Open Azure Data Factory Studio** tile.

   ![Screenshot that shows the tile for opening Azure Data Factory Studio in the Azure portal.](<../_media/open_data_factory_studio_from_portal_c45d0d.png>)

1. In Azure Data Factory Studio, you can add sample data flows from the template gallery. To browse the gallery, go to the **Author** tab. Select the plus sign, and then choose **Pipeline** > **Template gallery**.

   ![Screenshot that shows selections for opening the template gallery in Azure Data Factory Studio.](<../_media/open_template_gallery_from_data_factory_de1a42.png>)

1. Filter by the **Data flow** category to choose from the available templates.

   ![Screenshot that shows the template gallery filtered for data flows.](<../_media/template_gallery_filtered_for_data_flow_cc0df0.png>)

You can also add data flows directly to your data factory without using a template. On the **Author** tab in Azure Data Factory Studio, select the plus sign, and then choose **Data flow** > **Data flow**.  

![Screenshot that shows selections for creating an empty data flow directly.](<../_media/create_data_flow_directly_863d89.png>)

**Azure Synapse Analytics**

1. [Create a new Azure Synapse Analytics workspace by using the Azure portal](https://learn.microsoft.com/en-us/azure/data-factory/../synapse-analytics/quickstart-create-workspace).

1. In the portal, go to your workspace. Select **Overview**, and then select the **Open Synapse Studio** tile.

   ![Screenshot that shows the tile for opening Azure Synapse Analytics Studio in the Azure portal.](<../_media/open_synapse_studio_from_portal_7d2d70.png>)

1. In Azure Synapse Analytics Studio, you can add sample data flows from the template gallery. To browse the gallery, go to the **Integrate** tab. Select the plus sign, and then choose **Browse gallery**.

   ![Screenshot that shows selections for opening the template gallery in Azure Synapse Analytics Studio.](<../_media/open_template_gallery_from_synapse_3d57ee.png>)

1. Filter by the **Data flow** category to choose from the available templates.

   ![Screenshot that shows the template gallery filtered for data flows.](<../_media/synapse_template_gallery_filtered_for_da_183c69.png>)

You can also add data flows directly to your workspace without using a template. On the **Integrate** tab in Azure Synapse Analytics Studio, select the plus sign, and then choose **Pipeline**.

![Screenshot that shows selections for creating an empty pipeline directly.](<../_media/create_pipeline_in_synapse_5a1bd4.png>)

Then, in your pipeline, expand the **Move & transform** > **Activities** section and drag **Data flow** onto the canvas for the pipeline.

![Screenshot that shows selections for adding an empty data flow to a pipeline directly.](<../_media/add_data_flow_to_pipeline_synapse_91bd33.png>)

---

## Related content

* [Tutorial: Transform data using mapping data flows](<../03_Tutorials/tutorial_data_flow/_index.md>)
* [Source transformation in mapping data flows](<../07_Mapping_Data_Flows_and_Transforms/data_flow_source/_index.md>)
