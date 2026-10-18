---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_get_started/01_Prerequisites_Sample_data_sets"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-get-started"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Get started with PolyBase in SQL Server 2022 - Prerequisites + Sample data sets

[← overview](<_index.md>) · [External data source →](<02_External_data_source.md>) · section 1/9 of [Get started with PolyBase in SQL Server 2022](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/9)** - A tutorial for getting started with PolyBase in SQL Server 2022.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-get-started](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-get-started); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

Before using PolyBase in this tutorial, you must:

1. [Install PolyBase on Windows](<../polybase_installation/_index.md>) or [install PolyBase on Linux](<../polybase_linux_setup/_index.md>).
1. [Enable PolyBase in sp_configure](<../polybase_installation/_index.md>) if necessary.
1. Allow external network access to access publicly available Azure Blob storage at `pandemicdatalake.blob.core.windows.net` and `azureopendatastorage.blob.core.windows.net`.

If you're new to data virtualization and want to quickly test functionality, start by querying public data sets available in Azure Open Datasets, like the Bing COVID-19 dataset allowing anonymous access.

Use the following endpoints to query the Bing COVID-19 data sets: 

- Parquet: `abs://public@pandemicdatalake.blob.core.windows.net/curated/covid-19/bing_covid-19_data/latest/bing_covid-19_data.parquet`
- CSV: `abs://public@pandemicdatalake.blob.core.windows.net/curated/covid-19/bing_covid-19_data/latest/bing_covid-19_data.csv`

For a quick start, run this simple T-SQL query to get first insights into the data set. This query uses [OPENROWSET](https://learn.microsoft.com/en-us/sql/t-sql/functions/openrowset-transact-sql) to query a file stored in a publicly available storage account: 

```sql
SELECT TOP 10 * 
FROM OPENROWSET( 
 BULK 'abs://public@pandemicdatalake.blob.core.windows.net/curated/covid-19/bing_covid-19_data/latest/bing_covid-19_data.parquet', 
 FORMAT = 'parquet' 
) AS filerows;
```

You can continue data set exploration by appending `WHERE`, `GROUP BY` and other T-SQL clauses based on the result set of the first query.

If the first query fails on your SQL Server instance, network access is likely prevented to the public Azure storage account. Talk to your networking expert to enable access before you can proceed with querying.

Once you get familiar with querying public data sets, consider switching to nonpublic data sets that require providing credentials, granting access rights and configuring firewall rules. In many real-world scenarios you will operate primarily with private data sets.
