---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms/transform_data/01_Overview_Transform_natively_in_Azu"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/07_Mapping_Data_Flows_and_Transforms"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/transform-data"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transform data in Azure Data Factory and Azure Synapse Analytics - Overview + Transform natively in Azure Data Factory and Azure Synapse Analytics with data flows

[← overview](<_index.md>) · [External transformations →](<02_External_transformations.md>) · section 1/2 of [Transform data in Azure Data Factory and Azure Synapse Analytics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Transform data or process data in Azure Data Factory or Azure Synapse Analytics using Hadoop, ML Studio (classic), or Azure Data Lake Analytics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/transform-data](https://learn.microsoft.com/en-us/azure/data-factory/transform-data); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Overview

This article explains data transformation activities in Azure Data Factory and Synapse pipelines that you can use to transform and process your raw data into predictions and insights at scale. A transformation activity executes in a computing environment such as Azure Databricks or Azure HDInsight. It provides links to articles with detailed information on each transformation activity.

The service supports the following data transformation activities that can be added to [pipelines](<../../04_Core_Concepts/concepts_pipelines_activities/_index.md>) either individually or chained with another activity.

### Mapping data flows

Mapping data flows are visually designed data transformations in Azure Data Factory and Azure Synapse. Data flows allow data engineers to develop graphical data transformation logic without writing code. The resulting data flows are executed as activities within pipelines that use scaled-out Spark clusters. Data flow activities can be operationalized via existing scheduling, control, flow, and monitoring capabilities within the service. For more information, see [mapping data flows](<../concepts_data_flow_overview.md>).

### Data wrangling

Power Query in Azure Data Factory enables cloud-scale data wrangling, which allows you to do code-free data preparation at cloud scale iteratively. Data wrangling integrates with [Power Query Online](https://learn.microsoft.com/en-us/power-query/) and makes Power Query M functions available for data wrangling at cloud scale via spark execution. For more information, see [data wrangling in Azure Data Factory](<../wrangling_overview.md>).

> **Note**
> Power Query is currently only supported in Azure Data Factory, and not in Azure Synapse.  For a list of specific features supported in each service, see [Available features in Azure Data Factory & Azure Synapse Analytics pipelines](https://learn.microsoft.com/en-us/azure/data-factory/../synapse-analytics/data-integration/concepts-data-factory-differences).
