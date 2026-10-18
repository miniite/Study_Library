---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/data_flow_union"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-flow-union"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Union transformation in mapping data flow

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-union)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about the mapping data flow New Branch Transformation in Azure Data Factory and Synapse Analytics
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-flow-union](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-union); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

Data flows are available in both Azure Data Factory pipelines and Azure Synapse Analytics pipelines. This article applies to mapping data flows. If you're new to transformations, refer to the introductory article [Transform data using mapping data flows](<../03_Tutorials/tutorial_data_flow/_index.md>).

> **Tip**
>  For the equivalent transformation (**Append queries**) in Dataflow Gen2, see [A guide to Dataflow Gen2 for mapping data flow users](https://learn.microsoft.com/en-us/fabric/data-factory/guide-to-dataflows-for-mapping-data-flow-users).

Union combines multiple data streams into one, with the SQL Union of those streams as the new output from the Union transformation. All of the schema from each input stream will be combined inside of your data flow, without needing to have a join key.

You can combine n-number of streams in the settings table by selecting the "+" icon next to each configured row, including both source data and streams from existing transformations in your data flow.

Here's a short video walk through of the union transformation in the mapping data flow:

> [!VIDEO https://learn-video.azurefd.net/vod/player?id=b2efaa0d-096d-44e5-9ce0-71d6b68f3924]

![Union transformation](<../_media/union_ec7616.png>)

In this case, you can combine disparate metadata from multiple sources (in this example, three different source files) and combine them into a single stream:

![Union transformation overview](<../_media/union111_a8d4ae.png>)

To achieve this, add more rows in the Union Settings by including all source you wish to add. There's no need for a common lookup or join key:

![Union transformation settings](<../_media/unionsettings_641c20.png>)

If you set a Select transformation after your Union, you'll be able to rename overlapping fields or fields that weren't named from headerless sources. Select "Inspect" to see the combined metadata with 132 total columns in this example from three different sources:

![Union transformation final](<../_media/union333_ebed93.png>)

## Name and position

When you choose "union by name", each column value drops into the corresponding column from each source, with a new concatenated metadata schema.

If you choose "union by position", each column value drops into the original position from each corresponding source, resulting in a new combined stream of data where the data from each source is added to the same stream:

![Union output](<../_media/unionoutput_a52ac4.png>)

## Related content

Explore similar transformations including [Join](<data_flow_join.md>) and [Exists](<data_flow_exists.md>).
