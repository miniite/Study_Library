---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/data_flow_transformation_overview"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-flow-transformation-overview"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Mapping data flow transformation overview

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-transformation-overview)

<!-- explainer:start -->
> **From Microsoft Learn** - An overview of the different transformations available in mapping data flow
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-flow-transformation-overview](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-transformation-overview); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics 

Data flows are available in both Azure Data Factory pipelines and Azure Synapse Analytics pipelines. This article applies to mapping data flows. If you're new to transformations, refer to the introductory article [Transform data using mapping data flows](<../03_Tutorials/tutorial_data_flow/_index.md>).

> **Tip**
>  To compare these transformations to their Dataflow Gen2 equivalents, see [A guide to Dataflow Gen2 for mapping data flow users](https://learn.microsoft.com/en-us/fabric/data-factory/guide-to-dataflows-for-mapping-data-flow-users).

Below is a list of the transformations currently supported in mapping data flow. Click on each transformations to learn its configuration details.

| Name | Category | Description |
| ---- | -------- | ----------- |
| [Aggregate](<data_flow_aggregate.md>) | Schema modifier | Define different types of aggregations such as SUM, MIN, MAX, and COUNT grouped by existing or computed columns. | 
| [Alter row](<data_flow_alter_row.md>) | Row modifier | Set insert, delete, update, and upsert policies on rows. |
| [Assert](<data_flow_assert.md>) | Row modifier | Set assert rules for each row. |
| [Cast](<data_flow_cast.md>) | Schema modifier | Change column data types with type checking. |
| [Conditional split](<data_flow_conditional_split.md>) | Multiple inputs/outputs | Route rows of data to different streams based on matching conditions. |
| [Derived column](<data_flow_derived_column.md>) | Schema modifier | Generate new columns or modify existing fields using the data flow expression language. | 
| [External call](<data_flow_external_call.md>) | Schema modifier | Call external endpoints inline row-by-row. | 
| [Exists](<data_flow_exists.md>) | Multiple inputs/outputs | Check whether your data exists in another source or stream. | 
| [Filter](<data_flow_filter.md>) | Row modifier | Filter a row based upon a condition. |
| [Flatten](<data_flow_flatten.md>) | Formatters |  Take array values inside hierarchical structures such as JSON and unroll them into individual rows. |
| [Flowlet](<concepts_data_flow_flowlet.md>) | Flowlets |  Build and include custom re-usable transformation logic. |
| [Join](<data_flow_join.md>) | Multiple inputs/outputs |  Combine data from two sources or streams. |
| [Lookup](<data_flow_lookup.md>) | Multiple inputs/outputs | Reference data from another source. |
| [New branch](<data_flow_new_branch.md>) | Multiple inputs/outputs | Apply multiple sets of operations and transformations against the same data stream. |
| [Parse](<data_flow_parse.md>) | Formatters |  Parse text columns in your data stream that are strings of JSON, delimited text, or XML formatted text. |
| [Pivot](<data_flow_pivot.md>) | Schema modifier | An aggregation where one or more grouping columns has its distinct row values transformed into individual columns. |
| [Rank](<data_flow_rank.md>) | Schema modifier | Generate an ordered ranking based upon sort conditions |
| [Select](<data_flow_select.md>) | Schema modifier | Alias columns and stream names, and drop or reorder columns |
| [Sink](<data_flow_sink/_index.md>) | - | A final destination for your data |
| [Sort](<data_flow_sort.md>) | Row modifier | Sort incoming rows on the current data stream |
| [Source](<data_flow_source/_index.md>) | - | A data source for the data flow |
| [Stringify](<data_flow_stringify.md>) | Formatters | Turn complex types into plain strings |
| [Surrogate key](<data_flow_surrogate_key.md>) | Schema modifier | Add an incrementing non-business arbitrary key value |
| [Union](<data_flow_union.md>) | Multiple inputs/outputs | Combine multiple data streams vertically |
| [Unpivot](<data_flow_unpivot.md>) | Schema modifier | Pivot columns into row values |
| [Window](<data_flow_window.md>) | Schema modifier |  Define window-based aggregations of columns in your data streams. |
