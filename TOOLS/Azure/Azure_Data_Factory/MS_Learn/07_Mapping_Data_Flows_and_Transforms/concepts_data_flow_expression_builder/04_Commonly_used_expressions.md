---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/concepts_data_flow_expression_builder/04_Commonly_used_expressions"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/concepts-data-flow-expression-builder"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Build expressions in mapping data flow - Commonly used expressions

[← String interpolation](<03_String_interpolation.md>) · [overview ↑](<_index.md>) · section 4/4 of [Build expressions in mapping data flow](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Build expressions by using Expression Builder in mapping data flows in Azure Data Factory and Azure Synapse Analytics
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/concepts-data-flow-expression-builder](https://learn.microsoft.com/en-us/azure/data-factory/concepts-data-flow-expression-builder); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Convert to dates or timestamps

To include string literals in your timestamp output, wrap your conversion in `toString()`.

`toString(toTimestamp('12/31/2016T00:12:00', 'MM/dd/yyyy\'T\'HH:mm:ss'), 'MM/dd /yyyy\'T\'HH:mm:ss')`

To convert milliseconds from epoch to a date or timestamp, use `toTimestamp(<number of milliseconds>)`. If time is coming in seconds, multiply by 1,000.

`toTimestamp(1574127407*1000l)`

The trailing "l" at the end of the previous expression signifies conversion to a long type as inline syntax.

### Find time from epoch or Unix Time

toLong( 
    currentTimestamp() -
    toTimestamp('1970-01-01 00:00:00.000', 'yyyy-MM-dd HH:mm:ss.SSS')
) * 1000l

### Data flow time evaluation

Dataflow processes till milliseconds. For *2018-07-31T20:00:00.2170000*, you'll see *2018-07-31T20:00:00.217*  in output.
In the portal for the service, timestamp is being shown in the **current browser setting**, which can  eliminate 217, but when you'll run the data flow end to end, 217 (milliseconds part is processed as well). You can use toString(myDateTimeColumn) as expression and see full precision data in preview. Process datetime as datetime rather than string for all practical purposes.

## Related content

[Begin building data transformation expressions.](<../data_transformation_functions.md>)
