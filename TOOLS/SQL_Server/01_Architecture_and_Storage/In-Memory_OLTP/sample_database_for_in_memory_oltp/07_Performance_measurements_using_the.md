---
id: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP/sample_database_for_in_memory_oltp/07_Performance_measurements_using_the"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/01_Architecture_and_Storage/In-Memory_OLTP"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/sample-database-for-in-memory-oltp"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Sample database for in-memory OLTP - Performance measurements using the demo workload

[← Description of the sample tables and procedures - Stored procedures added by the sample](<06_Description_of_the_sample_tables_a.md>) · [Memory and disk space utilization in the sample →](<08_Memory_and_disk_space_utilization.md>) · section 7/9 of [Sample database for in-memory OLTP](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/9)** - Learn about the In-Memory OLTP feature and its performance benefits. This sample shows memory-optimized tables and natively compiled stored procedures.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/sample-database-for-in-memory-oltp](https://learn.microsoft.com/en-us/sql/relational-databases/in-memory-oltp/sample-database-for-in-memory-oltp); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**ostress** is a command-line tool that was developed by the Microsoft CSS SQL Server support team. This tool can be used to execute queries or run stored procedures in parallel. You can configure the number of threads to run a given T-SQL statement in parallel, and you can specify how many times the statement should be executed on this thread; **ostress** spins up the threads and execute the statement on all threads in parallel. After execution finishes for all threads, **ostress** reports the time taken for all threads to finish execution.

### Install ostress

**ostress** is installed as part of the Report Markup Language (RML) Utilities; there's no standalone installation for **ostress**.

Installation steps:

1. Download and run the x64 installation package for the RML utilities from the following page: [Download RML for SQL Server](https://www.microsoft.com/download/details.aspx?id=103126)

1. If there's a dialog box saying certain files are in use, select 'Continue'

### Run ostress

Ostress is run from the command-line prompt. It's most convenient to run the tool from the **RML Cmd Prompt**, which is installed as part of the RML Utilities.

To open the RML Cmd Prompt, follow these instructions:

In Windows, open the start menu by selecting the Windows key, and type `rml`. Select **RML Cmd Prompt**, which is in the list of search results.

Ensure that the command prompt is located in the RML Utilities installation folder.

The command-line options for **ostress** can be seen when simply running `ostress.exe` without any command-line options. The main options to consider for running **ostress** with this sample are as follows:

| Option | Description |
| --- | --- |
| `-S` | Name of SQL Server instance to connect to. |
| `-E` | Use Windows authentication to connect (default); if you use SQL Server authentication, use the options `-U` and `-P` to specify the username and password, respectively. |
| `-d` | Name of the database, for this example `AdventureWorks2025`. |
| `-Q` | The T-SQL statement to be executed. |
| `-n` | Number of connections processing each input file/query. |
| `-r` | The number of iterations for each connection to execute each input file/query. |

### Demo workload

The main stored procedure used in the demo workload is `Sales.usp_InsertSalesOrder_inmem/ondisk`. The script in the following example constructs a table-valued parameter (TVP) with sample data, and calls the procedure to insert a sales order with five line items.

The **ostress** tool is used to execute the stored procedure calls in parallel, to simulate clients inserting sales orders concurrently.

Reset the demo after each stress run executing `Demo.usp_DemoReset`. This procedure deletes the rows in the memory-optimized tables, truncates the disk-based tables, and executes a database checkpoint.

The following script is executed concurrently to simulate a sales order processing workload:

```sql
DECLARE @i AS INT = 0, @od AS Sales.SalesOrderDetailType_inmem, @SalesOrderID AS INT, @DueDate AS DATETIME2 = sysdatetime(), @CustomerID AS INT = RAND() * 8000, @BillToAddressID AS INT = RAND() * 10000, @ShipToAddressID AS INT = RAND() * 10000, @ShipMethodID AS INT = (RAND() * 5) + 1;
INSERT INTO @od
SELECT OrderQty,
       ProductID,
       SpecialOfferID
FROM Demo.DemoSalesOrderDetailSeed
WHERE OrderID = CAST ((RAND() * 106) + 1 AS INT);
WHILE (@i < 20)
    BEGIN
        EXECUTE Sales.usp_InsertSalesOrder_inmem
            @SalesOrderID OUTPUT,
            @DueDate,
            @CustomerID,
            @BillToAddressID,
            @ShipToAddressID,
            @ShipMethodID,
            @od;
        SET @i + = 1;
    END
```

With this script, each sample order that is constructed is inserted 20 times, through 20 stored procedures executed in a WHILE loop. The loop is used to account for the fact that the database is used to construct the sample order. In typical production environments, the mid-tier application constructs the sales order to be inserted.

The previous script inserts sales orders into memory-optimized tables. The script to insert sales orders into disk-based tables is derived by replacing the two occurrences of `_inmem` with `_ondisk`.

We use the **ostress** tool to execute the scripts using several concurrent connections. We use the parameter `-n` to control the number of connections, and the parameter `r` to control how many times the script is executed on each connection.

#### Run the workload

To test at scale we insert 10 million sales orders, using 100 connections. This test performs reasonably on a modest server (for example, 8 physical, 16 logical cores), and basic SSD storage for the log. If the test doesn't perform well on your hardware, take look at the section [Troubleshoot slow-running tests](#troubleshoot-slow-running-tests). If you want to reduce the level of stress for this test, lower the number of connections by changing the parameter `-n`. For example to lower the connection count to 40, change the parameter `-n100` to `-n40`.

As a performance measure for the workload we use the elapsed time as reported by `ostress.exe` after running the workload.

The following instructions and measurements use a workload that inserts 10 million sales orders. For instructions to run a scaled-down workload inserting 1 million sales orders, see the instructions in `In-Memory OLTP\readme.txt` that is part of the `SQLServer2016Samples.zip` archive.

#### Memory-optimized tables

We start by running the workload on memory-optimized tables. The following command opens 100 threads, each running for 5,000 iterations. Each iteration inserts 20 sales orders in separate transactions. There are 20 inserts per iteration to compensate for the fact that the database is used to generate the data to be inserted. This yield a total of 20 \* 5,000 \* 100 = 10,000,000 sales order inserts.

Open the **RML Cmd Prompt**, and execute the following command:

Select the **Copy** button to copy the command, and paste it into the RML Utilities command prompt.

```console
ostress.exe -n100 -r5000 -S. -E -dAdventureWorks2022 -q -Q"DECLARE @i AS INT = 0, @od AS Sales.SalesOrderDetailType_inmem, @SalesOrderID AS INT, @DueDate AS DATETIME2 = SYSDATETIME(), @CustomerID AS INT = RAND() * 8000, @BillToAddressID AS INT = RAND() * 10000, @ShipToAddressID AS INT = RAND() * 10000, @ShipMethodID AS INT = (RAND() * 5) + 1; INSERT INTO @od SELECT OrderQty, ProductID, SpecialOfferID FROM Demo.DemoSalesOrderDetailSeed WHERE OrderID = CAST ((RAND() * 106) + 1 AS INT); WHILE (@i < 20) BEGIN EXECUTE Sales.usp_InsertSalesOrder_inmem @SalesOrderID OUTPUT, @DueDate, @CustomerID, @BillToAddressID, @ShipToAddressID, @ShipMethodID, @od; SET @i + = 1; END"
```

On one test server with a total number of 8 physical (16 logical) cores, this took 2 minutes and 5 seconds. On a second test server with 24 physical (48 logical) cores, this took 1 minute and 0 seconds.

Observe the CPU utilization while the workload is running, for example using task manager. You see that CPU utilization is close to 100%. If this isn't the case, you have a log IO bottleneck see also [Troubleshoot slow-running tests](#troubleshoot-slow-running-tests).

#### Disk-based tables

The following command runs the workload on disk-based tables. This workload might take a while to execute, which is largely due to latch contention in the system. Memory-optimized tables are latch-free and thus don't suffer from this problem.

Open the RML Cmd Prompt, and execute the following command:

Select the **Copy** button to copy the command, and paste it into the RML Utilities command prompt.

```console
ostress.exe -n100 -r5000 -S. -E -dAdventureWorks2022 -q -Q"DECLARE @i AS INT = 0, @od AS Sales.SalesOrderDetailType_ondisk, @SalesOrderID AS INT, @DueDate AS DATETIME2 = sysdatetime(), @CustomerID AS INT = RAND() * 8000, @BillToAddressID AS INT = RAND() * 10000, @ShipToAddressID AS INT = RAND() * 10000, @ShipMethodID AS INT = (RAND() * 5) + 1; INSERT INTO @od SELECT OrderQty, ProductID, SpecialOfferID FROM Demo.DemoSalesOrderDetailSeed WHERE OrderID = CAST ((RAND() * 106) + 1 AS INT); WHILE (@i < 20) BEGIN EXECUTE Sales.usp_InsertSalesOrder_ondisk @SalesOrderID OUTPUT, @DueDate, @CustomerID, @BillToAddressID, @ShipToAddressID, @ShipMethodID, @od; SET @i + = 1; END"
```

On one test server with a total number of 8 physical (16 logical) cores, this took 41 minutes and 25 seconds. On a second test server with 24 physical (48 logical) cores, this took 52 minutes and 16 seconds.

The main factor in the performance difference between memory-optimized tables and disk-based tables in this test, is that when using disk-based tables, SQL Server can't fully utilize the CPU. The reason is latch contention: concurrent transactions are attempting to write to the same data page; latches are used to ensure only one transaction at a time can write to a page. The In-Memory OLTP engine is latch-free, and data rows aren't organized in pages. Thus, concurrent transactions don't block each other's inserts, thus enabling SQL Server to fully utilize the CPU.

You can observe the CPU utilization while the workload is running, for example using task manager. You see with disk-based tables the CPU utilization is far from 100%. On a test configuration with 16 logical processors, the utilization would hover around 24%.

Optionally, you can view the number of latch waits per second using Performance Monitor, with the performance counter `\SQL Server:Latches\Latch Waits/sec`.

#### Reset the demo

To reset the demo, open the RML Cmd Prompt, and execute the following command:

```console
ostress.exe -S. -E -dAdventureWorks2022 -Q"EXEC Demo.usp_DemoReset"
```

Depending on the hardware, this might take a few minutes to run.

We recommend a reset after every demo run. Because this workload is insert-only, each run consumes more memory, and thus a reset is required to prevent running out of memory. The amount of memory consumed after a run is discussed in Section [Memory utilization after running the workload](#memory-utilization-after-running-the-workload).

### Troubleshoot slow-running tests

Test results typically vary with hardware, and also the level of concurrency used in the test run. A couple of things to look for if the results aren't as expected:

- Number of concurrent transactions: When running the workload on a single thread, performance gain with In-Memory OLTP is likely less than 2X. Latch contention is only a significant problem if there's a high level of concurrency.

- Low number of cores available to SQL Server: This means there's a low level of concurrency in the system, as there can only be as many concurrently executing transactions as there are cores available to SQL.

  - Symptom: if the CPU utilization is high when running the workload on disk-based tables, this means there isn't a lot of contention, pointing to a lack of concurrency.

- Speed of the log drive: If the log drive can't keep up with the level of transaction throughput in the system, the workload becomes bottlenecked on log IO. Although logging is more efficient with In-Memory OLTP, if log IO is a bottleneck, the potential performance gain is limited.

  - Symptom: if the CPU utilization isn't close to 100% or is very spiky when running the workload on memory-optimized tables, it's possible there's a log IO bottleneck. This can be confirmed by opening Resource Monitor and looking at the queue length for the log drive.
