---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/polybase_get_started/05_Schema_inference"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-get-started"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Get started with PolyBase in SQL Server 2022 - Schema inference

[← Query multiple files and folders](<04_Query_multiple_files_and_folders.md>) · [File metadata functions →](<06_File_metadata_functions.md>) · section 5/9 of [Get started with PolyBase in SQL Server 2022](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/9)** - A tutorial for getting started with PolyBase in SQL Server 2022.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-get-started](https://learn.microsoft.com/en-us/sql/relational-databases/polybase/polybase-get-started); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Automatic schema inference helps you quickly write queries and explore data when you don't know file schemas. Schema inference only works with parquet files.

While convenient, inferred data types might be larger than the actual data types because there might be enough information in the source files to ensure the appropriate data type is used. This can lead to poor query performance. For example, parquet files don't contain metadata about maximum character column length, so the instance infers it as **varchar(8000)**.

Use the `sys.sp_describe_first_results_set` stored procedure to check the resulting data types of your query, such as the following example: 

```sql
EXEC sp_describe_first_result_set N'
 SELECT 
 vendorID, tpepPickupDateTime, passengerCount 
 FROM 
 OPENROWSET( 
  BULK ''yellow/*/*/*.parquet'', 
  DATA_SOURCE = ''NYCTaxiExternalDataSource'', 
  FORMAT=''parquet'' 
 ) AS nyc'; 
```

Once you know the data types, you can then specify them using the `WITH` clause to improve performance: 

```sql
SELECT TOP 100
 vendorID, tpepPickupDateTime, passengerCount 
FROM 
 OPENROWSET( 
  BULK 'yellow/*/*/*.parquet', 
  DATA_SOURCE = 'NYCTaxiExternalDataSource', 
  FORMAT='PARQUET' 
 ) 
WITH ( 
 vendorID varchar(4), -- we're using length of 4 instead of the inferred 8000 
 tpepPickupDateTime datetime2, 
 passengerCount int 
 ) AS nyc;
```

Since the schema of CSV files can't be automatically determined, columns must be always specified using the `WITH` clause: 

```sql
SELECT TOP 10 id, updated, confirmed, confirmed_change 
FROM OPENROWSET( 
 BULK 'bing_covid-19_data.csv', 
 DATA_SOURCE = 'MyExternalDataSource', 
 FORMAT = 'CSV', 
 FIRSTROW = 2 
) 
WITH ( 
 id int, 
 updated date, 
 confirmed int, 
 confirmed_change int 
) AS filerows; 
```
