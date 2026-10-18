---
id: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase/create_external_table_transact_sql/10_Arguments"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/08_Operations/Data_Virtualization_PolyBase"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-transact-sql"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# CREATE EXTERNAL TABLE (Transact-SQL) - Arguments

[← Syntax](<09_Syntax.md>) · [Permissions →](<11_Permissions.md>) · section 10/33 of [CREATE EXTERNAL TABLE (Transact-SQL)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/33)** - CREATE EXTERNAL TABLE (Transact-SQL) creates an external table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-transact-sql](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-table-transact-sql); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

#### *{ database_name.schema_name.table_name | schema_name.table_name | table_name }*

The one to three-part name of the table to create.

For an external table, SQL stores only the table metadata along with basic statistics about the file or folder that is referenced in Azure SQL Database. No actual data is moved or stored in Azure SQL Database when external tables are created.

> **Important**
> For best performance, if the external data source driver supports a three-part name, you should provide the three-part name.

#### \<column_definition> [ ,...*n* ]

`CREATE EXTERNAL TABLE` supports the ability to configure column name, data type, nullability, and collation. You can't use the `DEFAULT CONSTRAINT` on external tables. These data types aren't supported for columns in external tables for Azure SQL Database:

- **geography**
- **geometry**
- **hierarchyid**
- **image**
- **text**
- **ntext**
- **xml**
- **json**
- Any user-defined type

The column definitions, including the data types and number of columns, must match the data in the external files. If there's a mismatch, the file rows are rejected when querying the actual data.

#### Sharded external table options

Specifies the external data source (a non-SQL Server data source) and a distribution method for the [Elastic query](https://learn.microsoft.com/en-us/azure/azure-sql/database/elastic-query-overview).

#### LOCATION = '*folder_or_filepath*'

Specifies the folder or the file path and file name for the actual data in Azure Data Lake Gen2 or Azure Blob Storage. The location starts from the root folder. The root folder is the data location specified in the external data source. `CREATE EXTERNAL TABLE` doesn't create the path and folder.

If you specify `LOCATION` to be a folder, a query that selects from the external table retrieves files from the folder but not all of its subfolders.

Azure SQL Managed Instance can't find files in subfolders or hidden folders. It also doesn't return files for which the file name begins with an underline (`_`) or a period (`.`).

In the following image example, if `LOCATION='/webdata/'`, a query returns rows from `mydata.txt`. It doesn't return `mydata2.txt` because it's in a subfolder, it doesn't return `mydata3.txt` because it's in a hidden folder, and it doesn't return `_hidden.txt` because it's a hidden file.

![Diagram of folders and file data for external tables.](<../../../_media/aps_polybase_folder_traversal_805119.png>)

#### DATA_SOURCE

DATA_SOURCE specifies the name of the external data source that contains the location of the external data. To create an external data source, use [CREATE EXTERNAL DATA SOURCE](<../create_external_data_source_transact_sql/_index.md>). For an example in elastic query, `DATA_SOURCE` is the shard map, see [Create external tables](https://learn.microsoft.com/en-us/azure/sql-database/sql-database-elastic-query-horizontal-partitioning#13-create-external-tables).

#### FILE_FORMAT = *external_file_format_name*

Specifies the name of the external file format object that stores the file type and compression method for the external data. To create an external file format, use [CREATE EXTERNAL FILE FORMAT](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-external-file-format-transact-sql).

#### SCHEMA_NAME and OBJECT_NAME

*For use with elastic query only.*

The `SCHEMA_NAME` and `OBJECT_NAME` clauses map the external table definition to a table in a different schema. If omitted, the schema of the remote object is assumed to be `dbo`, and its name is assumed to be identical to the external table name being defined. This is useful if the name of your remote table is already taken in the database where you want to create the external table. For example, you want to define an external table to get an aggregate view of catalog views or DMVs on your scaled out data tier. Since catalog views and DMVs already exist locally, you can't use their names for the external table definition. Instead, use a different name and use the catalog view's or the DMV's name in the `SCHEMA_NAME` and/or `OBJECT_NAME` clauses. For an example, see [Create external tables](https://learn.microsoft.com/en-us/azure/sql-database/sql-database-elastic-query-horizontal-partitioning#13-create-external-tables).

#### DISTRIBUTION

*For use with elastic query only.*

Optional. This argument is only required for databases of type `SHARD_MAP_MANAGER`. This argument controls whether a table is treated as a sharded table or a replicated table. With `SHARDED (<column name>)` tables, the data from different tables don't overlap. `REPLICATED` specifies that tables have the same data on every shard. `ROUND_ROBIN` indicates that an application-specific method is used to distribute the data.

The `DISTRIBUTION` clause specifies the data distribution used for this table. The query processor utilizes the information provided in the `DISTRIBUTION` clause to build the most efficient query plans.

- `SHARDED` means data is horizontally partitioned across the databases. The partitioning key for the data distribution is the `sharding_column_name` parameter.
- `REPLICATED` means that identical copies of the table are present on each database. It's your responsibility to ensure that the replicas are identical across the databases.
- `ROUND_ROBIN` means that the table is horizontally partitioned using an application-dependent distribution method.
