---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/sample_database_for_in_memory_oltp/02_Install_the_in_memory_OLTP_sample"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/sample-database-for-in-memory-oltp"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Sample database for in-memory OLTP - Install the in-memory OLTP sample based on AdventureWorks

[← Overview](<01_Overview.md>) · [Description of the sample tables and procedures →](<03_Description_of_the_sample_tables_a.md>) · section 2/9 of [Sample database for in-memory OLTP](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/9)** - Learn about the In-Memory OLTP feature and its performance benefits. This sample shows memory-optimized tables and natively compiled stored procedures.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/sample-database-for-in-memory-oltp](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/sample-database-for-in-memory-oltp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Follow these steps to install the sample:

1. Download `AdventureWorks2016_EXT.bak` and `SQLServer2016Samples.zip` from <https://github.com/microsoft/sql-server-samples/releases/tag/adventureworks> to a local folder, for example `C:\Temp`.

1. Restore the database backup using Transact-SQL or SQL Server Management Studio:

   1. Identify the target folder and filename for the data file, for example:

      ```output
      H:\DATA\AdventureWorks2022_Data.mdf
      ```

   1. Identify the target folder and filename for the log file, for example:

      ```output
      I:\DATA\AdventureWorks2022_log.ldf
      ```

      1. The log file should be placed on a different drive than the data file, ideally a low latency drive such as an SSD or PCIe storage, for maximum performance.

   Example T-SQL script:

   ```sql
   RESTORE DATABASE [AdventureWorks2022]
     FROM DISK = N'C:\temp\AdventureWorks2022.bak'
       WITH FILE = 1,
     MOVE N'AdventureWorks2022_Data' TO N'h:\DATA\AdventureWorks2022_Data.mdf',
     MOVE N'AdventureWorks2022_Log' TO N'i:\DATA\AdventureWorks2022_log.ldf',
     MOVE N'AdventureWorks2022_mod' TO N'h:\data\AdventureWorks2022_mod'
    GO
   ```

1. To view the sample scripts and workload, unpack the file `SQLServer2016Samples.zip` to a local folder. Consult the file `In-Memory OLTP\readme.txt` for instructions on running the workload.
