---
id: "TOOLS/Databricks/MS_Learn/10_Data_sharing/read_data_open"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/10_Data_sharing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-open"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Read data shared with bearer tokens

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-open)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to read data that has been shared with you using the OpenSharing open sharing protocol, which uses a credential file (token-based security) for access.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-open](https://learn.microsoft.com/en-us/azure/databricks/opensharing/read-data-open); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how to read data shared with you using the OpenSharing *open sharing* protocol with bearer tokens. It includes instructions for reading shared data using the following tools:

- [Iceberg clients](#iceberg)
- [Apache Spark](#apache-spark)
- [Pandas](#pandas)
- [Power BI](#power-bi)
- [Tableau](#tableau)

In this sharing model, you use a credential file, shared with a member of your team by the data provider, to gain secure read access to shared data. Access persists as long as the credential is valid and the provider continues to share the data. Providers manage credential expiration and rotation. Updates to the data are available in near real time. You can read and make copies of the shared data, but you cannot modify the source data.

Note

If data has been shared with you using Databricks-to-Databricks OpenSharing, you don't need a credential file to access data, and this page doesn't apply to you. Instead, see [Read data shared using Databricks-to-Databricks OpenSharing (for recipients)](<../read_data_databricks/_index.md>).

The following sections describe how to use Apache Spark, `pandas`, Power BI, and Iceberg clients to access and read shared data using the credential file. For a full list of OpenSharing connectors and information about how to use them, see the [OpenSharing open source documentation](https://opensharing.io). If you run into trouble accessing the shared data, contact the data provider.

## Sections (read in order)

1. [Prerequisites + Iceberg clients: Read shared data](<01_Prerequisites_Iceberg_clients_Read.md>)
2. [Apache Spark: Read shared data](<02_Apache_Spark_Read_shared_data.md>)
3. [Pandas: Read shared data](<03_Pandas_Read_shared_data.md>)
4. [Power BI: Read shared data](<04_Power_BI_Read_shared_data.md>)
5. [Tableau: Read shared data](<05_Tableau_Read_shared_data.md>)
