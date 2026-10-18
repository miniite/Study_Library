---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/data_flow_window_functions"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-flow-window-functions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Window functions in mapping data flows

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-window-functions)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about window functions in mapping data flows.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-flow-window-functions](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-window-functions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

Data flows are available in both Azure Data Factory pipelines and Azure Synapse Analytics pipelines. This article applies to mapping data flows. If you're new to transformations, refer to the introductory article [Transform data using mapping data flows](<../03_Tutorials/tutorial_data_flow/_index.md>).

This article provides details about window functions supported by Azure Data Factory and Azure Synapse Analytics in mapping data flows.

## Window function list

The following functions are available only in window transformations.

| Window function | Task |
|----|----|
| [cumeDist](<data_flow_expressions_usage/_index.md>) | Computes the position of a value relative to all values in the partition. The result is the number of rows preceding or equal to the current row in the ordering of the partition divided by the total number of rows in the window partition. Any tie values in the ordering evaluate to the same position.  |
| [denseRank](<data_flow_expressions_usage/_index.md>) | Computes the rank of a value in a group of values specified in a window's order by clause. The result is one plus the number of rows preceding or equal to the current row in the ordering of the partition. The values don't produce gaps in the sequence. The `denseRank` function works even when data isn't sorted and looks for change in values.  |
| [lag](<data_flow_expressions_usage/_index.md>) | Gets the value of the first parameter evaluated `n` rows before the current row. The second parameter is the number of rows to look back, and the default value is `1`. If there aren't as many rows, a value of `null` is returned unless a default value is specified.  |
| [lead](<data_flow_expressions_usage/_index.md>) | Gets the value of the first parameter evaluated `n` rows after the current row. The second parameter is the number of rows to look forward, and the default value is `1`. If there aren't as many rows, a value of `null` is returned unless a default value is specified.  |
| [nTile](<data_flow_expressions_usage/_index.md>) | Divides the rows for each window partition into `n` buckets ranging from `1` to at most `n`. Bucket values differ by at most `1`. If the number of rows in the partition doesn't divide evenly into the number of buckets, the remainder values are distributed one per bucket, starting with the first bucket. The ```NTile``` function is useful for the calculation of ```tertiles```, quartiles, deciles, and other common summary statistics.<br><br> The function calculates two variables during initialization. The size of a regular bucket has one extra row added to it. Both variables are based on the size of the current partition. During the calculation process, the function keeps track of the current row number, the current bucket number, and the row number at which the bucket changes (`bucketThreshold`). When the current row number reaches bucket threshold, the bucket value increases by one. The threshold increases by the bucket size (plus one extra if the current bucket is padded).  |
| [rank](<data_flow_expressions_usage/_index.md>) | Computes the rank of a value in a group of values specified in a window's order by clause. The result is one plus the number of rows preceding or equal to the current row in the ordering of the partition. The values produce gaps in the sequence. The `rank` function works even when data isn't sorted and looks for change in values.  |
| [rowNumber](<data_flow_expressions_usage/_index.md>) | Assigns a sequential row numbering for rows in a window starting with `1`.  |
|||

## Related content

- List of all [aggregate functions](<data_flow_aggregate_functions.md>).
- List of all [array functions](<data_flow_array_functions.md>).
- List of all [cached lookup functions](<data_flow_cached_lookup_functions.md>).
- List of all [conversion functions](<data_flow_conversion_functions.md>).
- List of all [date and time functions](<data_flow_date_time_functions.md>).
- List of all [expression functions](<data_flow_expression_functions.md>).
- List of all [map functions](<data_flow_map_functions.md>).
- List of all [metafunctions](<data_flow_metafunctions.md>).
- Usage details of all [data transformation expressions](<data_flow_expressions_usage/_index.md>).
- Learn how to use [Expression Builder](<concepts_data_flow_expression_builder/_index.md>).
