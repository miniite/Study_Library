---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/wrangling_functions/04_Group_by"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/wrangling-functions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transformation functions in Power Query for data wrangling - Group by

[← Merging/Joining tables](<03_Merging_Joining_tables.md>) · [Known unsupported functions →](<05_Known_unsupported_functions.md>) · section 4/6 of [Transformation functions in Power Query for data wrangling](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - An overview of available Data Wrangling functions in Azure Data Factory
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/wrangling-functions](https://learn.microsoft.com/en-us/azure/data-factory/wrangling-functions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use [Table.Group](https://learn.microsoft.com/en-us/powerquery-m/table-group) to aggregate values.
* Must be used with an aggregation function
* Supported aggregation functions:
    [List.Sum](https://learn.microsoft.com/en-us/powerquery-m/list-sum),
    [List.Count](https://learn.microsoft.com/en-us/powerquery-m/list-count),
    [List.Average](https://learn.microsoft.com/en-us/powerquery-m/list-average),
    [List.Min](https://learn.microsoft.com/en-us/powerquery-m/list-min),
    [List.Max](https://learn.microsoft.com/en-us/powerquery-m/list-max),
    [List.StandardDeviation](https://learn.microsoft.com/en-us/powerquery-m/list-standarddeviation),
    [List.First](https://learn.microsoft.com/en-us/powerquery-m/list-first),
    [List.Last](https://learn.microsoft.com/en-us/powerquery-m/list-last)

## Sorting

Use [Table.Sort](https://learn.microsoft.com/en-us/powerquery-m/table-sort) to sort values.

## Reducing Rows

Keep and Remove Top, Keep Range (corresponding M functions,
    only supporting counts, not conditions:
    [Table.FirstN](https://learn.microsoft.com/en-us/powerquery-m/table-firstn),
    [Table.Skip](https://learn.microsoft.com/en-us/powerquery-m/table-skip),
    [Table.RemoveFirstN](https://learn.microsoft.com/en-us/powerquery-m/table-removefirstn),
    [Table.Range](https://learn.microsoft.com/en-us/powerquery-m/table-range),
    [Table.MinN](https://learn.microsoft.com/en-us/powerquery-m/table-minn),
    [Table.MaxN](https://learn.microsoft.com/en-us/powerquery-m/table-maxn))
