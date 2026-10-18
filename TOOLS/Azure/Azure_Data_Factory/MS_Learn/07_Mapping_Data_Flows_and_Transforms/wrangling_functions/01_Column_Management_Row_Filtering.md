---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/wrangling_functions/01_Column_Management_Row_Filtering"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/wrangling-functions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transformation functions in Power Query for data wrangling - Column Management + Row Filtering

[← overview](<_index.md>) · [Adding and Transforming Columns →](<02_Adding_and_Transforming_Columns.md>) · section 1/6 of [Transformation functions in Power Query for data wrangling](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - An overview of available Data Wrangling functions in Azure Data Factory
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/wrangling-functions](https://learn.microsoft.com/en-us/azure/data-factory/wrangling-functions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Column Management

* Selection: [Table.SelectColumns](https://learn.microsoft.com/en-us/powerquery-m/table-selectcolumns)
* Removal: [Table.RemoveColumns](https://learn.microsoft.com/en-us/powerquery-m/table-removecolumns)
* Renaming: [Table.RenameColumns](https://learn.microsoft.com/en-us/powerquery-m/table-renamecolumns), [Table.PrefixColumns](https://learn.microsoft.com/en-us/powerquery-m/table-prefixcolumns), [Table.TransformColumnNames](https://learn.microsoft.com/en-us/powerquery-m/table-transformcolumnnames)
* Reordering: [Table.ReorderColumns](https://learn.microsoft.com/en-us/powerquery-m/table-reordercolumns)

Use  M function [Table.SelectRows](https://learn.microsoft.com/en-us/powerquery-m/table-selectrows) to filter on the following conditions:

* Equality and inequality
* Numeric, text, and date comparisons (but not DateTime)
* Numeric information such as [Number.IsEven](https://learn.microsoft.com/en-us/powerquery-m/number-iseven)/[Odd](https://learn.microsoft.com/en-us/powerquery-m/number-iseven)
* Text containment using [Text.Contains](https://learn.microsoft.com/en-us/powerquery-m/text-contains), [Text.StartsWith](https://learn.microsoft.com/en-us/powerquery-m/text-startswith), or [Text.EndsWith](https://learn.microsoft.com/en-us/powerquery-m/text-endswith)
* Date ranges including all the 'IsIn' [Date functions](https://learn.microsoft.com/en-us/powerquery-m/date-functions)) 
* Combinations of these using and, or, or not conditions
