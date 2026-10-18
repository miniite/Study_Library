---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_get_started/04_Query_multiple_files_and_folders"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-get-started"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Get started with PolyBase in SQL Server 2022 - Query multiple files and folders

[← Query data sources using OPENROWSET](<03_Query_data_sources_using_OPENROWSE.md>) · [Schema inference →](<05_Schema_inference.md>) · section 4/9 of [Get started with PolyBase in SQL Server 2022](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/9)** - A tutorial for getting started with PolyBase in SQL Server 2022.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-get-started](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-get-started); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `OPENROWSET` command also allows querying multiple files or folders by using wildcards in the BULK path.

The following example uses the [NYC yellow taxi trip records open data set](https://learn.microsoft.com/en-us/azure/open-datasets/dataset-taxi-yellow):

First, create the external data source:

```sql
--Create the data source first
CREATE EXTERNAL DATA SOURCE NYCTaxiExternalDataSource 
WITH (LOCATION = 'abs://nyctlc@azureopendatastorage.blob.core.windows.net');
```

Now we can query all files with .parquet extension in folders. For example, here we'll query only those files matching a name pattern: 

```sql
SELECT TOP 10 * 
FROM OPENROWSET( 
 BULK 'yellow/puYear=*/puMonth=*/*.parquet', 
 DATA_SOURCE = 'NYCTaxiExternalDataSource', 
 FORMAT = 'parquet' 
) AS filerows;
```

When querying multiple files or folders, all files accessed with the single `OPENROWSET` must have the same structure (such as the same number of columns and data types). Folders can't be traversed recursively.
