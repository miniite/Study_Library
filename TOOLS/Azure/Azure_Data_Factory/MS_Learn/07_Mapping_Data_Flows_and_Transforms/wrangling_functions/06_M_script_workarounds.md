---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/wrangling_functions/06_M_script_workarounds"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/wrangling-functions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transformation functions in Power Query for data wrangling - M script workarounds

[← Known unsupported functions](<05_Known_unsupported_functions.md>) · [overview ↑](<_index.md>) · section 6/6 of [Transformation functions in Power Query for data wrangling](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - An overview of available Data Wrangling functions in Azure Data Factory
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/wrangling-functions](https://learn.microsoft.com/en-us/azure/data-factory/wrangling-functions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### ```SplitColumn```

An alternate for split by length and by position is listed below

* Table.AddColumn(Source, "First characters", each Text.Start([Email], 7), type text)
* Table.AddColumn(#"Inserted first characters", "Text range", each Text.Middle([Email], 4, 9), type text)

This option is accessible from the Extract option in the ribbon

![Power Query Add Column](<../../_media/power_query_split_463add.png>)

### ```Table.CombineColumns```

* Table.AddColumn(RemoveEmailColumn, "Name", each [FirstName] & " " & [LastName])

### Pivots

* Select Pivot transformation from the PQ editor and select your pivot column

![Power Query Pivot Common](<../../_media/power_query_pivot_1_4a765e.png>)

* Next, select the value column and the aggregate function

![Power Query Pivot Selector](<../../_media/power_query_pivot_2_ca97e7.png>)

* When you click OK, you'll see the data in the editor updated with the pivoted values
* You'll also see a warning message that the transformation may be unsupported
* To fix this warning, expand the pivoted list manually using the PQ editor
* Select Advanced Editor option from the ribbon
* Expand the list of pivoted values manually
* Replace List.Distinct() with the list of values like this:
```
#"Pivoted column" = Table.Pivot(Table.TransformColumnTypes(#"Changed column type 1", {{"genres", type text}}), {"Drama", "Horror", "Comedy", "Musical", "Documentary"}, "genres", "Rating", List.Average)
in
  #"Pivoted column"
```

> [!VIDEO https://learn-video.azurefd.net/vod/player?id=02987a4c-9444-4f3b-acf7-89a3e91ff5f7]

### Formatting date/time columns

To set the date/time format when using Power Query ADF, please follow these sets to set the format.

![Power Query Change Type](<../../_media/power_query_date_2_339174.png>)

1. Select the column in the Power Query UI and choose Change Type > Date/Time
2. You'll see a warning message
3. Open Advanced Editor and change ```TransformColumnTypes``` to ```TransformColumns```. Specify the format and culture based on the input data.

![Power Query Editor](<../../_media/power_query_date_3_787474.png>)

```
#"Changed column type 1" = Table.TransformColumns(#"Duplicated column", {{"start - Copy", each DateTime.FromText(_, [Format = "yyyy-MM-dd HH:mm:ss", Culture = "en-us"]), type datetime}})
```

> [!VIDEO https://learn-video.azurefd.net/vod/player?id=d4c91bf6-2c21-4ab7-ab4d-695d039327ec]

## Related content

Learn how to [create a data wrangling Power Query in ADF](<../../03_Tutorials/wrangling_tutorial.md>).
