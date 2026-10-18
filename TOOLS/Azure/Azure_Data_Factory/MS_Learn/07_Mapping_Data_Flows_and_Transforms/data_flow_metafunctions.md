---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/data_flow_metafunctions"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-flow-metafunctions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Metafunctions in mapping data flows

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-metafunctions)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about metafunctions in mapping data flows.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-flow-metafunctions](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-metafunctions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

Data flows are available in both Azure Data Factory pipelines and Azure Synapse Analytics pipelines. This article applies to mapping data flows. If you're new to transformations, refer to the introductory article [Transform data using mapping data flows](<../03_Tutorials/tutorial_data_flow/_index.md>).

This article provides details about metafunctions supported by Azure Data Factory and Azure Synapse Analytics in mapping data flows.

## Metafunction list

Metafunctions primarily function on metadata in your data flow.

| Metafunction  | Task |
|----|----|
| [byItem](<data_flow_expressions_usage/_index.md>) | Finds a subitem within a structure or an array of a structure. If there are multiple matches, the first match is returned. If there are no matches, a `NULL` value is returned. The returned value must be type converted by one of the type conversion actions (such as `? date` and `? string`). Address column names known at design time only by their names. Computed inputs aren't supported, but you can use parameter substitutions  |
| [byOrigin](<data_flow_expressions_usage/_index.md>) | Selects a column value by name in the origin stream. The second argument is the origin stream name. If there are multiple matches, the first match is returned. If there are no matches, a `NULL` value is returned. The returned value must be type converted by one of the type conversion functions (such as `TO_DATE` and `TO_STRING`). Address column names known at design time only by their names. Computed inputs aren't supported, but you can use parameter substitutions.  |
| [byOrigins](<data_flow_expressions_usage/_index.md>) | Selects an array of columns by name in the stream. The second argument is the stream where it originated from. If there are multiple matches, the first match is returned. If there are no matches, a `NULL` value is returned. The returned value must be type converted by one of the type conversion functions (such as `TO_DATE` and `TO_STRING`). Address column names known at design time only by their names. Computed inputs aren't supported, but you can use parameter substitutions.|
| [byName](<data_flow_expressions_usage/_index.md>) | Selects a column value by name in the stream. You can pass an optional stream name as the second argument. If there are multiple matches, the first match is returned. If there are no matches, a `NULL` value is returned. The returned value must be type converted by one of the type conversion functions (such as `TO_DATE` and `TO_STRING`). Address column names known at design time only by their names. Computed inputs aren't supported, but you can use parameter substitutions.  |
| [byNames](<data_flow_expressions_usage/_index.md>) | Selects an array of columns by name in the stream. You can pass an optional stream name as the second argument. If there are multiple matches, the first match is returned. If there are no matches for a column, the entire output is a `NULL` value. The returned value requires a type conversion function (such as `toDate` and `toString`). Address column names known at design time only by their names. Computed inputs aren't supported, but you can use parameter substitutions.|
| [byPath](<data_flow_expressions_usage/_index.md>) | Finds a hierarchical path by name in the stream. You can pass an optional stream name as the second argument. If no such path is found, it returns a `NULL` value. Address column names/paths known at design time only by their names or dot notation paths. Computed inputs aren't supported, but you can use parameter substitutions.  |
| [byPosition](<data_flow_expressions_usage/_index.md>) | Selects a column value by its relative position (1 based) in the stream. If the position is out of bounds, it returns a `NULL` value. The returned value must be type converted by one of the type conversion functions (such as `TO_DATE` and `TO_STRING`). Computed inputs aren't supported, but you can use parameter substitutions.  |
| [hasPath](<data_flow_expressions_usage/_index.md>) | Checks if a certain hierarchical path exists by name in the stream. You can pass an optional stream name as the second argument. Address column names/paths known at design time only by their names or dot notation paths. Computed inputs aren't supported, but you can use parameter substitutions.  |
| [originColumns](<data_flow_expressions_usage/_index.md>) | Gets all output columns for an origin stream where columns were created. Must be enclosed in another function.|
| [hex](<data_flow_expressions_usage/_index.md>) | Returns a hex string representation of a binary value.|
| [unhex](<data_flow_expressions_usage/_index.md>) | Unhexes a binary value from its string representation. You can use it with `sha2` and `md5` to convert from string to binary representation.|
|||

## Related content

- List of all [aggregate functions](<data_flow_aggregate_functions.md>).
- List of all [array functions](<data_flow_array_functions.md>).
- List of all [cached lookup functions](<data_flow_cached_lookup_functions.md>).
- List of all [conversion functions](<data_flow_conversion_functions.md>).
- List of all [date and time functions](<data_flow_date_time_functions.md>).
- List of all [expression functions](<data_flow_expression_functions.md>).
- List of all [map functions](<data_flow_map_functions.md>).
- List of all [window functions](<data_flow_window_functions.md>).
- Usage details of all [data transformation expressions](<data_flow_expressions_usage/_index.md>).
- Learn how to use [Expression Builder](<concepts_data_flow_expression_builder/_index.md>).
