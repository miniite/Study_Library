---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/data_flow_aggregate_functions"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/data-flow-aggregate-functions"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Aggregate functions in mapping data flows

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-aggregate-functions)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about aggregate functions in mapping data flows.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/data-flow-aggregate-functions](https://learn.microsoft.com/en-us/azure/data-factory/data-flow-aggregate-functions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/yes_a05e1c.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

Data flows are available in both Azure Data Factory pipelines and Azure Synapse Analytics pipelines. This article applies to mapping data flows. If you're new to transformations, refer to the introductory article [Transform data using mapping data flows](<../03_Tutorials/tutorial_data_flow/_index.md>).

This article provides details about aggregate functions supported by Azure Data Factory and Azure Synapse Analytics in mapping data flows.

## Aggregate function list

The following functions are available only in aggregate, pivot, unpivot, and window transformations.

| Aggregate function | Task |
|----|----|
| [approxDistinctCount](<data_flow_expressions_usage/_index.md>) | Gets the approximate aggregate count of distinct values for a column. The optional second parameter is to control the estimation error.|
| [avg](<data_flow_expressions_usage/_index.md>) | Gets the average of values of a column.  |
| [avgIf](<data_flow_expressions_usage/_index.md>) | Gets the average of values of a column, based on criteria.  |
| [collect](<data_flow_expressions_usage/_index.md>) | Collects all values of the expression in the aggregated group into an array. During this process, you can collect and transform structures to alternate structures. The number of items is equal to the number of rows in that group and can contain null values. The number of collected items should be small.  |
| [collectUnique](<data_flow_expressions_usage/_index.md>) | Collects all values of the expression in the aggregated group into a unique array. During this process, you can collect and transform structures to alternate structures. The number of items is smaller or equal to the number of rows in that group and can contain null values. The number of collected items should be small. |
| [count](<data_flow_expressions_usage/_index.md>) | Gets the aggregate count of values. If the optional columns are specified, it ignores `NULL` values in the count.  |
| [countAll](<data_flow_expressions_usage/_index.md>) | Gets the aggregate count of values, including `NULL` values.  |
| [countDistinct](<data_flow_expressions_usage/_index.md>) | Gets the aggregate count of distinct values of a set of columns.  |
| [countAllDistinct](<data_flow_expressions_usage/_index.md>) | Gets the aggregate count of distinct values of a set of columns, including `NULL` values.  |
| [countIf](<data_flow_expressions_usage/_index.md>) | Gets the aggregate count of values, based on criteria. If the optional column is specified, it ignores `NULL` values in the count.  |
| [covariancePopulation](<data_flow_expressions_usage/_index.md>) | Gets the population covariance between two columns.  |
| [covariancePopulationIf](<data_flow_expressions_usage/_index.md>) | Gets the population covariance of two columns, based on criteria.  |
| [covarianceSample](<data_flow_expressions_usage/_index.md>) | Gets the sample covariance of two columns.  |
| [covarianceSampleIf](<data_flow_expressions_usage/_index.md>) | Gets the sample covariance of two columns, based on criteria.  |
| [first](<data_flow_expressions_usage/_index.md>) | Gets the first value of a column group. If the second parameter `ignoreNulls` is omitted, false is assumed.  |
| [isDistinct](<data_flow_expressions_usage/_index.md>) | Finds if a column or set of columns is distinct. It doesn't count null as a distinct value.|
| [kurtosis](<data_flow_expressions_usage/_index.md>) | Gets the kurtosis of a column.  |
| [kurtosisIf](<data_flow_expressions_usage/_index.md>) | Gets the kurtosis of a column, based on criteria.  |
| [last](<data_flow_expressions_usage/_index.md>) | Gets the last value of a column group. If the second parameter `ignoreNulls` is omitted, false is assumed.  |
| [max](<data_flow_expressions_usage/_index.md>) | Gets the maximum value of a column.  |
| [maxIf](<data_flow_expressions_usage/_index.md>) | Gets the maximum value of a column, based on criteria.  |
| [mean](<data_flow_expressions_usage/_index.md>) | Gets the mean of values of a column. Same as `AVG`.  |
| [meanIf](<data_flow_expressions_usage/_index.md>) | Gets the mean of values of a column, based on criteria. Same as `avgIf`.  |
| [min](<data_flow_expressions_usage/_index.md>) | Gets the minimum value of a column.  |
| [minIf](<data_flow_expressions_usage/_index.md>) | Gets the minimum value of a column, based on criteria.  |
| [skewness](<data_flow_expressions_usage/_index.md>) | Gets the skewness of a column.  |
| [skewnessIf](<data_flow_expressions_usage/_index.md>) | Gets the skewness of a column, based on criteria.  |
| [stddev](<data_flow_expressions_usage/_index.md>) | Gets the standard deviation of a column.  |
| [stddevIf](<data_flow_expressions_usage/_index.md>) | Gets the standard deviation of a column, based on criteria.  |
| [stddevPopulation](<data_flow_expressions_usage/_index.md>) | Gets the population standard deviation of a column.  |
| [stddevPopulationIf](<data_flow_expressions_usage/_index.md>) | Gets the population standard deviation of a column, based on criteria.  |
| [stddevSample](<data_flow_expressions_usage/_index.md>) | Gets the sample standard deviation of a column.  |
| [stddevSampleIf](<data_flow_expressions_usage/_index.md>) | Gets the sample standard deviation of a column, based on criteria.  |
| [sum](<data_flow_expressions_usage/_index.md>) | Gets the aggregate sum of a numeric column.  |
| [sumDistinct](<data_flow_expressions_usage/_index.md>) | Gets the aggregate sum of distinct values of a numeric column.  |
| [sumDistinctIf](<data_flow_expressions_usage/_index.md>) | Gets the aggregate sum of a numeric column, based on criteria. The condition can be based on any column.  |
| [sumIf](<data_flow_expressions_usage/_index.md>) | Gets the aggregate sum of a numeric column, based on criteria. The condition can be based on any column.  |
| [topN](<data_flow_expressions_usage/_index.md>) | Gets the top `N` values for this column.  |
| [variance](<data_flow_expressions_usage/_index.md>) | Gets the variance of a column.  |
| [varianceIf](<data_flow_expressions_usage/_index.md>) | Gets the variance of a column, based on criteria.  |
| [variancePopulation](<data_flow_expressions_usage/_index.md>) | Gets the population variance of a column.  |
| [variancePopulationIf](<data_flow_expressions_usage/_index.md>) | Gets the population variance of a column, based on criteria.  |
| [varianceSample](<data_flow_expressions_usage/_index.md>) | Gets the unbiased variance of a column.  |
| [varianceSampleIf](<data_flow_expressions_usage/_index.md>) | Gets the unbiased variance of a column, based on criteria.  |
|||

## Related content

- List of all [array functions](<data_flow_array_functions.md>).
- List of all [cached lookup functions](<data_flow_cached_lookup_functions.md>).
- List of all [conversion functions](<data_flow_conversion_functions.md>).
- List of all [date and time functions](<data_flow_date_time_functions.md>).
- List of all [expression functions](<data_flow_expression_functions.md>).
- List of all [map functions](<data_flow_map_functions.md>).
- List of all [metafunctions](<data_flow_metafunctions.md>).
- List of all [window functions](<data_flow_window_functions.md>).
- Usage details of all [data transformation expressions](<data_flow_expressions_usage/_index.md>).
- Learn how to use [Expression Builder](<concepts_data_flow_expression_builder/_index.md>).
