---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/unity_rest/01_Create_read_and_write_using_the_Un"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/external-access/unity-rest"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Access Databricks tables from Delta clients - Create, read, and write using the Unity REST API

[← overview](<_index.md>) · [Requirements →](<02_Requirements.md>) · section 1/5 of [Access Databricks tables from Delta clients](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to create, read, and write to Databricks tables from external Delta clients using the Unity REST API.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/external-access/unity-rest](https://learn.microsoft.com/en-us/azure/databricks/external-access/unity-rest); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Unity REST API provides external clients create, read, and write access to tables registered to Unity Catalog. Configure access using the [workspace URL](https://docs.databricks.com/aws/en/workspace/workspace-details#workspace-url) as the endpoint. The following table types are accessible:

| Table type | Read | Write | Create |
| --- | --- | --- | --- |
| Managed Delta | Yes | Yes\* | Yes\* |
| External Delta | Yes | Yes | Yes |

\* Supported for managed Delta tables with [catalog commits](<../../21_Tables/catalog_commits.md>).

## Supported clients

Apache Spark is supported for creating, reading, and writing to Unity Catalog managed and external Delta tables using the Unity REST API.

The following clients are supported in Beta. Contact your Azure Databricks account team if you are interested in using them:

- Apache Flink
- DuckDB
- StreamNative
- Starburst
