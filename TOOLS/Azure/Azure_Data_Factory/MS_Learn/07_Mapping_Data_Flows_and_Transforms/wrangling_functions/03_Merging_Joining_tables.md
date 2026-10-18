---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/wrangling_functions/03_Merging_Joining_tables"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/wrangling-functions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transformation functions in Power Query for data wrangling - Merging/Joining tables

[← Adding and Transforming Columns](<02_Adding_and_Transforming_Columns.md>) · [Group by →](<04_Group_by.md>) · section 3/6 of [Transformation functions in Power Query for data wrangling](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - An overview of available Data Wrangling functions in Azure Data Factory
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/wrangling-functions](https://learn.microsoft.com/en-us/azure/data-factory/wrangling-functions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

* Power Query will generate a nested join (Table.NestedJoin; users can also
    manually write
    [Table.AddJoinColumn](https://learn.microsoft.com/en-us/powerquery-m/table-addjoincolumn)).
    Users must then expand the nested join column into a non-nested join
    (Table.ExpandTableColumn, not supported in any other context).
* The M function
    [Table.Join](https://learn.microsoft.com/en-us/powerquery-m/table-join) can
    be written directly to avoid the need for an additional expansion
    step, but the user must ensure that there are no duplicate column names
    among the joined tables
* Supported Join Kinds:
    Inner,
    LeftOuter,
    RightOuter,
    FullOuter
* Both
    [Value.Equals](https://learn.microsoft.com/en-us/powerquery-m/value-equals)
    and
    [Value.NullableEquals](https://learn.microsoft.com/en-us/powerquery-m/value-nullableequals)
    are supported as key equality comparers
