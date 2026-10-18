---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/data_flow_map_functions"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-flow-map-functions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Map functions in mapping data flows

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-map-functions)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about map functions in mapping data flows.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-flow-map-functions](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-map-functions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

Data flows are available in both Azure Data Factory pipelines and Azure Synapse Analytics pipelines. This article applies to mapping data flows. If you're new to transformations, refer to the introductory article [Transform data using mapping data flows](<../03_Tutorials/tutorial_data_flow/_index.md>).

This article provides details about map functions supported by Azure Data Factory and Azure Synapse Analytics in mapping data flows.

## Map function list

  Map functions perform operations on map data types.

| Map function | Task |
|----|----|
| [associate](<data_flow_expressions_usage/_index.md>) | Creates a map of key/values. All the keys and values should be of the same type. If no items are specified, it defaults to a map of string to string type. Same as a ```[ -> ]``` creation operator. Keys and values should alternate with each other.|
| [keyValues](<data_flow_expressions_usage/_index.md>) | Creates a map of key/values. The first parameter is an array of keys. The second parameter is the array of values. Both arrays should have equal length.|
| [mapAssociation](<data_flow_expressions_usage/_index.md>) | Transforms a map by associating the keys to new values. Returns an array. It takes a mapping function where you can address the item as `#key` and the current value as `#value`. |
| [reassociate](<data_flow_expressions_usage/_index.md>) | Transforms a map by associating the keys to new values. It takes a mapping function where you can address the item as `#key` and the current value as `#value`.  |
|||

## Related content

- List of all [aggregate functions](<data_flow_aggregate_functions.md>).
- List of all [array functions](<data_flow_array_functions.md>).
- List of all [cached lookup functions](<data_flow_cached_lookup_functions.md>).
- List of all [conversion functions](<data_flow_conversion_functions.md>).
- List of all [date and time functions](<data_flow_date_time_functions.md>).
- List of all [expression functions](<data_flow_expression_functions.md>).
- List of all [metafunctions](<data_flow_metafunctions.md>).
- List of all [window functions](<data_flow_window_functions.md>).
- Usage details of all [data transformation expressions](<data_flow_expressions_usage/_index.md>).
- Learn how to use [Expression Builder](<concepts_data_flow_expression_builder/_index.md>).
