---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/data_flow_assert"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-flow-assert"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Assert transformation in mapping data flow

**Learn page** · `feature-guide` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-assert)

<!-- explainer:start -->
> **From Microsoft Learn** - Set assertions for mapping data flows
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-flow-assert](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-assert); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

Data flows are available in both Azure Data Factory pipelines and Azure Synapse Analytics pipelines. This article applies to mapping data flows. If you're new to transformations, refer to the introductory article [Transform data using mapping data flows](<../03_Tutorials/tutorial_data_flow/_index.md>).

> **Tip**
>  The Assert transformation isn't currently supported in Dataflow Gen2. For a list of supported transformations and their equivalents, see [A guide to Dataflow Gen2 for mapping data flow users](https://learn.microsoft.com/en-us/fabric/data-factory/guide-to-dataflows-for-mapping-data-flow-users).

The Assert transformation enables you to build custom rules inside your mapping data flows for data quality and data validation. You can build rules that determine whether values meet an expected value domain. Additionally, you can build rules that check for row uniqueness. The Assert transformation helps to determine if each row in your data meets a set of criteria. The Assert transformation also allows you to set custom error messages when data validation rules aren't met.

> [!VIDEO https://learn-video.azurefd.net/vod/player?id=d7dab33e-7008-45f8-b982-1451b157900a]

![Assert type](<../_media/data_flow_assert_001_208dca.png>)

## Configuration

In the assert transformation configuration panel, you choose the type of assert, provide a unique name for the assertion, optional description, and define the expression and optional filter. The data preview pane indicates which rows failed your assertions. Additionally, you can test each row tag downstream using ```isError()``` and ```hasError()``` for rows that failed assertions.

![Assert settings](<../_media/assert_output_f2d9f2.png>)

### Assert type

1. Expect true: The result of your expression must evaluate to a boolean true result. Use this setting to validate domain value ranges in your data.
2. Expect unique: Set a column or an expression as a uniqueness rule in your data. Use this setting to tag duplicate rows.
3. Expect exists: This option is only available when you selected a second incoming stream. Exists looks at both streams and determine if the rows exist in both streams based on the columns or the expressions that you specified. To add the second stream for exists, select ```Additional streams```.

![Assert configuration](<../_media/assert_configuration_f99bde.png>)

### Fail data flow

Select ```fail data flow``` if you wish to have your data flow activity fail immediately as soon as the assertion rule fails.

### Assert ID

Assert ID is a property where you enter a (string) name for your assertion. You are able to use the identifier later downstream in your data flow using ```hasError()``` or to output the assertion failure code. Assert IDs must be unique within each dataflow.

### Assert description

Enter a string description for your assertion here. You can use expressions and row-context column values here as well.

### Filter

Filter is an optional property where you can filter the assertion to only a subset of rows based on your expression value.

### Expression

Enter an expression for evaluation for each of your assertions. You can have multiple assertions for each assert transformation. Each type of assertion requires an expression that ADF needs to evaluate to test if the assertion passed.

### Ignore NULLs

By default, the assert transformation includes NULLs in row assertion evaluation. You can choose to ignore NULLs with this property.

## Direct assert row failures

When an assertion fails, you can optionally direct those error rows to a file in Azure by using the "Errors" tab on the sink transformation. You also have an option on the sink transformation to not output rows with assertion failures at all by ignoring error rows.

## Examples

```
source(output(
		AddressID as integer,
		AddressLine1 as string,
		AddressLine2 as string,
		City as string,
		StateProvince as string,
		CountryRegion as string,
		PostalCode as string,
		rowguid as string,
		ModifiedDate as timestamp
	),
	allowSchemaDrift: true,
	validateSchema: false,
	isolationLevel: 'READ_UNCOMMITTED',
	format: 'table') ~> source1
source(output(
		CustomerID as integer,
		AddressID as integer,
		AddressType as string,
		rowguid as string,
		ModifiedDate as timestamp
	),
	allowSchemaDrift: true,
	validateSchema: false,
	isolationLevel: 'READ_UNCOMMITTED',
	format: 'table') ~> source2
source1, source2 assert(expectExists(AddressLine1 == AddressLine1, false, 'nonUS', true(), 'only valid for U.S. addresses')) ~> Assert1
```

## Data flow script

### Examples

```
source1, source2 assert(expectTrue(CountryRegion == 'United States', false, 'nonUS', null, 'only valid for U.S. addresses'),
	expectExists(source1@AddressID == source2@AddressID, false, 'assertExist', StateProvince == 'Washington', toString(source1@AddressID) + ' already exists in Washington'),
	expectUnique(source1@AddressID, false, 'uniqueness', null, toString(source1@AddressID) + ' is not unique')) ~> Assert1

```    

## Related content

* Use the [Select transformation](<data_flow_select.md>) to select and validate columns.
* Use the [Derived column transformation](<data_flow_derived_column.md>) to transform column values.
