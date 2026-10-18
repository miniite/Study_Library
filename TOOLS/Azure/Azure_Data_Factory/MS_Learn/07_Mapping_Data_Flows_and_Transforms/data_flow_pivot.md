---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/data_flow_pivot"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-flow-pivot"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pivot transformation in mapping data flow

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-pivot)

<!-- explainer:start -->
> **From Microsoft Learn** - Pivot data from rows to columns using mapping data flow Pivot Transformation in Azure Data Factory and Synapse Analytics pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-flow-pivot](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-pivot); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

Data flows are available in both Azure Data Factory pipelines and Azure Synapse Analytics pipelines. This article applies to mapping data flows. If you're new to transformations, refer to the introductory article [Transform data using mapping data flows](<../03_Tutorials/tutorial_data_flow/_index.md>).

> **Tip**
>  For the equivalent transformation (**Pivot column**) in Dataflow Gen2, see [A guide to Dataflow Gen2 for mapping data flow users](https://learn.microsoft.com/en-us/fabric/data-factory/guide-to-dataflows-for-mapping-data-flow-users).

Use the pivot transformation to create multiple columns from the unique row values of a single column. Pivot is an aggregation transformation where you select group by columns and generate pivot columns using [aggregate functions](<data_flow_aggregate_functions.md>).

> [!VIDEO https://learn-video.azurefd.net/vod/player?id=10a0178b-4ae1-4af7-a092-84d90ff2e284]

## Configuration

The pivot transformation requires three different inputs: group by columns, the pivot key, and how to generate the pivoted columns

### Group by

![Group by options](<../_media/pivot_2_4713ab.png>)

Select which columns to aggregate the pivoted columns over. The output data groups all rows with the same group by values into one row. The aggregation done in the pivoted column occurs over each group.

This section is optional. If no group by columns are selected, the entire data stream is aggregated and only one row is output.

### Pivot key

![Pivot key](<../_media/pivot3_4532a4.png>)

The pivot key is the column whose row values get pivoted into new columns. By default, the pivot transformation creates a new column for each unique row value.

In the section labeled **Value**, you can enter specific row values to be pivoted. Only the row values entered in this section are pivoted. Enabling **Null value** creates a pivoted column for the null values in the column.

### Pivoted columns

![Pivoted columns](<../_media/pivot4_95f144.png>)

For each unique pivot key value that becomes a column, generate an aggregated row value for each group. You can create multiple columns per pivot key. Each pivot column must contain at least one [aggregate function](<data_flow_aggregate_functions.md>).

**Column name pattern:** Select how to format the column name of each pivot column. The outputted column name is a combination of the pivot key value, column prefix, and optional prefix, suffix, middle characters. 

**Column arrangement:** If you generate more than one pivot column per pivot key, choose how you want the columns to be ordered. 

**Column prefix:** If you generate more than one pivot column per pivot key, enter a column prefix for each column. This setting is optional if you only have one pivoted column.

## Help graphic

The help graphic shows how the different pivot components interact with one another

![Pivot help graphics](<../_media/pivot5_8ba594.png>)

## Pivot metadata

If no values are specified in the pivot key configuration, the pivoted columns are dynamically generated at run time. The number of pivoted columns equals the number of unique pivot key values multiplied by the number of pivot columns. As this can be a changing number, the UX doesn't display the column metadata in the **Inspect** tab and there's no column propagation. To transformation these columns, use the [column pattern](<concepts_data_flow_column_pattern.md>) capabilities of mapping data flow. 

If specific pivot key values are set, the pivoted columns appear in the metadata. The column names are available to you in the Inspect and Sink mapping.

### Generate metadata from drifted columns

Pivot generates new column names dynamically based on row values. You can add these new columns into the metadata that can be referenced later in your data flow. To do this, use the [map drifted](<concepts_data_flow_schema_drift.md#map-drifted-columns-quick-action>) quick action in data preview. 

![Pivot columns](<../_media/newpivot1_cf83c1.png>)

### Sinking pivoted columns

Although pivoted columns are dynamic, they can still be written into your destination data store. Enable **Allow schema drift** in your sink settings. This allows you to write columns that aren't included in metadata. You won't see the new dynamic names in your column metadata, but the schema drift option allows you to land the data.

### Rejoin original fields

The pivot transformation only projects the group by and pivoted columns. If you want your output data to include other input columns, use a [self join](<data_flow_join.md#self-join>) pattern.

## Data flow script

### Syntax

```
<incomingStreamName>
    pivot(groupBy(Tm),
        pivotBy(<pivotKeyColumn, [<specifiedColumnName1>,...,<specifiedColumnNameN>]),
        <pivotColumnPrefix> = <pivotedColumnValue>,
        columnNaming: '< prefix >< $N | $V ><middle >< $N | $V >< suffix >',
        lateral: { 'true' | 'false'}
    ) ~> <pivotTransformationName
```
### Example

The screens shown in the configuration section, have the following data flow script:

```
BasketballPlayerStats pivot(groupBy(Tm),
    pivotBy(Pos),
    {} = count(),
    columnNaming: '$V$N count',
    lateral: true) ~> PivotExample

```

## Related content

Try the [unpivot transformation](<data_flow_unpivot.md>) to turn column values into row values.
