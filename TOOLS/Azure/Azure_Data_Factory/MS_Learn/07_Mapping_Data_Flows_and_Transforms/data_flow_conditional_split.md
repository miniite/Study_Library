---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/data_flow_conditional_split"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-flow-conditional-split"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Conditional split transformation in mapping data flow

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-conditional-split)

<!-- explainer:start -->
> **From Microsoft Learn** - Split data into different streams using the conditional split transformation in a mapping data flow in Azure Data Factory or Synapse Analytics
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-flow-conditional-split](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-conditional-split); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

Data flows are available in both Azure Data Factory pipelines and Azure Synapse Analytics pipelines. This article applies to mapping data flows. If you're new to transformations, refer to the introductory article [Transform data using mapping data flows](<../03_Tutorials/tutorial_data_flow/_index.md>).

> **Tip**
>  For the equivalent transformation (**Reference**) in Dataflow Gen2, see [A guide to Dataflow Gen2 for mapping data flow users](https://learn.microsoft.com/en-us/fabric/data-factory/guide-to-dataflows-for-mapping-data-flow-users).

The conditional split transformation routes data rows to different streams based on matching conditions. The conditional split transformation is similar to a CASE decision structure in a programming language. The transformation evaluates expressions, and based on the results, directs the data row to the specified stream.

> [!VIDEO https://learn-video.azurefd.net/vod/player?id=232f117d-99a3-4742-8c68-b6dc4d7c6172]

## Configuration

The **Split on** setting determines whether the row of data flows to the first matching stream or every stream it matches to.

Use the data flow expression builder to enter an expression for the split condition. To add a new condition, click on the plus icon in an existing row. A default stream can be added as well for rows that don't match any condition.

![Shows the Conditional Split UI with selections as described above.](<../_media/conditionalsplit1_bc931d.png>)

## Data flow script

### Syntax

```
<incomingStream>
    split(
        <conditionalExpression1>
        <conditionalExpression2>
        ...
        disjoint: {true | false}
    ) ~> <splitTx>@(stream1, stream2, ..., <defaultStream>)
```

### Example

The below example is a conditional split transformation named `SplitByYear` that takes in incoming stream `CleanData`. This transformation has two split conditions `year < 1960` and `year > 1980`. `disjoint` is false because the data goes to the first matching condition rather than all matching conditions. Every row matching the first condition goes to output stream `moviesBefore1960`. All remaining rows matching the second condition go to output stream `moviesAFter1980`. All other rows flow through the default stream `AllOtherMovies`.

In the service UI, this transformation looks like the below image:

![Shows the Conditional Split UI with selections as described above.](<../_media/conditionalsplit1_bc931d.png>)

The data flow script for this transformation is in the snippet below:

```
CleanData
    split(
        year < 1960,
	    year > 1980,
	    disjoint: false
    ) ~> SplitByYear@(moviesBefore1960, moviesAfter1980, AllOtherMovies)
```

## Related content

Common data flow transformations used with conditional split are the [join transformation](<data_flow_join.md>), [lookup transformation](<data_flow_lookup.md>), and the [select transformation](<data_flow_select.md>)
