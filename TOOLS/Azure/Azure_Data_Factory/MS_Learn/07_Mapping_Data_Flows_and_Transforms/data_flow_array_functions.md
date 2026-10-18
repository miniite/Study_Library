---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/data_flow_array_functions"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-flow-array-functions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Array functions in mapping data flows

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-array-functions)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about array functions in mapping data flows.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-flow-array-functions](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-array-functions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

Data flows are available in both Azure Data Factory pipelines and Azure Synapse Analytics pipelines. This article applies to mapping data flows. If you're new to transformations, refer to the introductory article [Transform data using mapping data flows](<../03_Tutorials/tutorial_data_flow/_index.md>).

This article provides details about array functions supported by Azure Data Factory and Azure Synapse Analytics in mapping data flows.

## Array function list

Array functions perform transformations on data structures that are arrays. Special keywords address array elements and indexes:

* ```#acc``` represents a value that you want to include in your single output when you reduce an array.
* ```#index``` represents the current array index, along with array index numbers ```#index2, #index3 ...```.
* ```#item``` represents the current element value in the array.

| Array function | Task |
|----|----|
| [array](<data_flow_expressions_usage/_index.md>) | Creates an array of items. All items should be of the same type. If no items are specified, an empty string array is the default. Same as a [] creation operator.  |
| [at](<data_flow_expressions_usage/_index.md>) | Finds the element at an array index. The index is 1 based. Out-of-bounds index results in a null value. Finds a value in a map when given a key. If the key isn't found, it returns null.|
| [contains](<data_flow_expressions_usage/_index.md>) | Returns true if any element in the provided array evaluates as true in the provided predicate. The `contains` function expects a reference to one element in the predicate function as `#item`.  |
| [distinct](<data_flow_expressions_usage/_index.md>) | Returns a distinct set of items from an array.|
| [except](<data_flow_expressions_usage/_index.md>) | Returns a difference set of one array from another dropping duplicates.|
| [filter](<data_flow_expressions_usage/_index.md>) | Filters elements out of the array that don't meet the provided predicate. The `filter` function expects a reference to one element in the predicate function as `#item`.  |
| [find](<data_flow_expressions_usage/_index.md>) | Finds the first item from an array that matches the condition. It takes a `filter` function where you can address the item in the array as `#item`. For deeply nested maps, you can refer to the parent maps by using the `#item_n(#item_1, #item_2...)` notation.  |
| [flatten](<data_flow_expressions_usage/_index.md>) | Flattens an array or arrays into a single array. Arrays of atomic items are returned unaltered. The last argument is optional and is defaulted to false to flatten recursively more than one level deep.|
| [in](<data_flow_expressions_usage/_index.md>) | Checks if an item is in the array.  |
| [intersect](<data_flow_expressions_usage/_index.md>) | Returns an intersection set of distinct items from two arrays.|
| [map](<data_flow_expressions_usage/_index.md>) | Maps each element of the array to a new element by using the provided expression. The `map` function expects a reference to one element in the expression function as `#item`.  |
| [mapIf](<data_flow_expressions_usage/_index.md>) | Conditionally maps an array to another array of the same or smaller length. The values can be of any data type, including `structTypes`. It takes a mapping function where you can address the item in the array as `#item` and the current index as `#index`. For deeply nested maps, you can refer to the parent maps by using the ``#item_[n](#item_1, #index_1...)`` notation.|
| [mapIndex](<data_flow_expressions_usage/_index.md>) | Maps each element of the array to a new element by using the provided expression. The `map` function expects a reference to one element in the expression function as `#item` and a reference to the element index as `#index`.  |
| [mapLoop](<data_flow_expressions_usage/_index.md>) | Loops through from 1 to length to create an array of that length. It takes a mapping function where you can address the index in the array as `#index`. For deeply nested maps, you can refer to the parent maps by using the `#index_n(#index_1, #index_2...)` notation.|
| [reduce](<data_flow_expressions_usage/_index.md>) | Accumulates elements in an array. The `reduce` function expects a reference to an accumulator and one element in the first expression function as `#acc` and `#item`. It expects the resulting value as `#result` to be used in the second expression function.  |
| [size](<data_flow_expressions_usage/_index.md>) | Finds the size of an array or map type.  |
| [slice](<data_flow_expressions_usage/_index.md>) | Extracts a subset of an array from a position. Position is 1 based. If the length is omitted, it defaults to the end of the string.  |
| [sort](<data_flow_expressions_usage/_index.md>) | Sorts the array by using the provided predicate function. The `sort` function expects a reference to two consecutive elements in the expression function as `#item1` and `#item2`.  |
| [unfold](<data_flow_expressions_usage/_index.md>) | Unfolds an array into a set of rows and repeats the values for the remaining columns in every row.|
| [union](<data_flow_expressions_usage/_index.md>) | Returns a union set of distinct items from two arrays.|
|||

## Other available functions

- List of all [aggregate functions](<data_flow_aggregate_functions.md>).
- List of all [cached lookup functions](<data_flow_cached_lookup_functions.md>).
- List of all [conversion functions](<data_flow_conversion_functions.md>).
- List of all [date and time functions](<data_flow_date_time_functions.md>).
- List of all [expression functions](<data_flow_expression_functions.md>).
- List of all [map functions](<data_flow_map_functions.md>).
- List of all [metafunctions](<data_flow_metafunctions.md>).
- List of all [window functions](<data_flow_window_functions.md>).

## Related content

- [Usage details of all data transformation expressions](<data_flow_expressions_usage/_index.md>)
- [Learn how to use Expression Builder](<concepts_data_flow_expression_builder/_index.md>)
