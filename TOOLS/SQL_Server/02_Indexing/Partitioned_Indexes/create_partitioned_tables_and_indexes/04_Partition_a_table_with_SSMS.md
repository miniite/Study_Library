---
id: "TOOLS/SQL_Server/02_Indexing/Partitioned_Indexes/create_partitioned_tables_and_indexes/04_Partition_a_table_with_SSMS"
level: 4
type: "note"
topic: "TOOLS/SQL_Server/02_Indexing/Partitioned_Indexes"
tools: ["SQL_Server"]
source: "https://learn.microsoft.com/en-us/sql/relational-databases/partitions/create-partitioned-tables-and-indexes"
license: "Microsoft Learn docs (MicrosoftDocs/sql-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create partitioned tables and indexes - Partition a table with SSMS

[← Create a partitioned table on multiple filegroups with Transact-SQL](<03_Create_a_partitioned_table_on_mult.md>) · [Query metadata of partitioned tables and indexes →](<05_Query_metadata_of_partitioned_tabl.md>) · section 4/6 of [Create partitioned tables and indexes](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Create partitioned tables and indexes
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/sql/relational-databases/partitions/create-partitioned-tables-and-indexes](https://learn.microsoft.com/en-us/sql/relational-databases/partitions/create-partitioned-tables-and-indexes); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Follow the steps in this section to optionally create filegroups and corresponding files, then create a partitioned table or partition an existing table using the **Create Partition Wizard** in SQL Server Management Studio (SSMS). The **Create Partition Wizard** is available in SSMS for SQL Server and Azure SQL Managed Instance. For Azure SQL Database, refer to [Create a partitioned table on one filegroup using Transact-SQL](#create-a-partitioned-table-on-one-filegroup-using-transact-sql).

### Create new filegroups (optional)

If you wish to place your partitioned table on one or more new [filegroups](<../partitioned_tables_and_indexes/02_Components_and_concepts.md#filegroups>), follow the steps in this section. Both SQL Server and Azure SQL Managed Instance support creating filegroups and files. For Azure SQL Managed Instance, the path for any files created will automatically be configured for you.

1. In Object Explorer, right-click the database in which you want to create a partitioned table and select **Properties**.

1. In the **Database Properties -** *database_name* dialog box, under **Select a page**, select **Filegroups**.

1. Under **Rows**, select **Add**. In the new row, enter the filegroup name.

    > **Warning**
    > When specifying multiple filegroups, you must always have one extra filegroup in addition to the number of filegroups specified for the boundary values when you are creating partitions.

1. Continue adding rows until you have created all of the filegroups for the partitioned table or tables.

1. Select **OK**.

1. Under **Select a page**, select **Files**.

1. Under **Rows**, select **Add**. In the new row, enter a filename and select a filegroup.

1. Continue adding rows until you have created at least one file for each filegroup.

### Create a partitioned table

1. Optionally, expand the **Tables** folder and create a table as you normally would. For more information, see [Create tables (Database Engine)](https://learn.microsoft.com/en-us/sql/relational-databases/tables/create-tables-database-engine). Alternatively, you can specify an existing table in the next step.

1. Right-click the table that you wish to partition, point to **Storage**, and then select **Create Partition...**.

1. In the **Create Partition Wizard**, on the **Welcome to the Create Partition Wizard** page, select **Next**.

1. On the **Select a Partitioning Column** page, in the **Available partitioning columns** grid, select the column on which you want to partition your table. Only columns with data types that can be used to partition data will be displayed in the **Available partitioning columns** grid. If you select a computed column as the partitioning column, the column must be created as a persisted column.

     The choices you have for the partitioning column and the values range are determined primarily by the extent to which your data can be grouped in a logical way. For example, you might choose to divide your data into logical groupings by months or quarters of a year. The queries you plan to make against your data determine whether this logical grouping is adequate for managing your table partitions. All data types are valid for use as partitioning columns, except **text**, **ntext**, **image**, **xml**, **timestamp**, **varchar(max)**, **nvarchar(max)**, **varbinary(max)**, alias data types, or common language runtime (CLR) user-defined data types.

     The following additional options are available on this page:

     **Collocate this table to the selected partitioned table**  
     Allows you to select a partitioned table that contains related data to join with this table on the partitioning column. Tables with partitions joined on the partitioning columns are typically queried more efficiently.

     **Storage-align non-unique indexes and unique indexes with an indexed partition column**  
     Aligns all indexes of the table that are partitioned with the same partition scheme. When a table and its indexes are aligned, you can move partitions in and out of partitioned tables more effectively, because your data is partitioned in the same way.

     After selecting the partitioning column and any other options, select **Next**.

1. On the **Select a Partition Function** page, under **Select partition function**, select either **New partition function** or **Existing partition function**. If you choose **New partition function**, enter the name of the function. If you choose **Existing partition function**, select the name of the function you'd like to use from the list. The **Existing partition function** option won't be available if there are no other partition functions on the database.

     After completing this page, select **Next**.

1. On the **Select a Partition Scheme** page, under **Select partition scheme**, select either **New partition scheme** or **Existing partition scheme**. If you choose **New partition scheme**, enter the name of the scheme. If you choose **Existing partition scheme**, select the name of the scheme you'd like to use from the list. The **Existing partition scheme** option won't be available if there are no other partition schemes on the database.

     After completing this page, select **Next**.

1. On the **Map Partitions** page, under **Range**, select either **Left boundary** or **Right boundary**. **Left boundary** specifies that the highest bounding value will be included within a partition. **Right boundary** specifies that the lowest bounding value will be included in each partition. Learn more about right and left ranges in [Partition function](<../partitioned_tables_and_indexes/02_Components_and_concepts.md#partition-function>).

    When specifying multiple boundary points, you must always enter one extra row in addition to the rows assigning boundary values to a filegroup.

    In the **Select filegroups and specify boundary values** grid, under **Filegroup**, select the filegroup into which you want to partition your data. Under **Boundary**, enter the boundary value for each filegroup. If you wish to assign multiple or all partitions to the same filegroup, select the same filegroup name for each row. If you select a filegroup on a single row and boundary value is left empty, the partition function maps the whole table or index into a single partition using the partition function name.

    The following additional options are available on this page:

    **Set Boundaries...**  
    Opens the **Set Boundary Values** dialog box to select the boundary values and date ranges you want for your partitions. This option is only available when you have selected a partitioning column that contains one of the following data types: **date**, **datetime**, **smalldatetime**, **datetime2**, or **datetimeoffset**.

    **Estimate storage**  
    Estimates rowcount, required space, and available space for storage for each filegroup specified for the partitions. These values are displayed in the grid as read-only values.

    The **Set Boundary Values** dialog box allows for the following additional options:

    **Start date**  
    Selects the starting date for the range values of your partitions.

    **End date**  
    Selects the ending date for the range values of your partitions. If you selected **Left boundary** on the **Map Partitions** page, this date will be the last value for each filegroup/partition. If you selected **Right boundary** on the **Map Partitions** page, this date will be the first value in the next-to-last filegroup.

     **Date range**  
     Selects the date granularity or range value increment you want for each partition.

     After completing this page, select **Next**.

1. In the **Select an Output Option** page, specify how you want to complete your partitioned table. Select **Create Script** to create a SQL script based the previous pages in the wizard. Select **Run immediately** to create the new partitioned table after completing all remaining pages in the wizard. Select **Schedule** to create the new partitioned table at a predetermined time in the future.

     If you select **Create script**, the following options are available under **Script options**:

     **Script to file**  
     Generates the script as a `.sql` file. Enter a file name and location in the **File name** box or select **Browse** to open the **Script File Location** dialog box. From **Save As**, select **Unicode text** or **ANSI text**.

     **Script to Clipboard**  
     Saves the script to the Clipboard.

     **Script to New Query Window**  
     Generates the script to a new Query Editor window. This is the default selection.

     If you select **Schedule**, select **Change schedule**.

    1. In the **New Job Schedule** dialog box, in the **Name** box, enter the job schedule's name.

    1. On the **Schedule type** list, select the type of schedule:

        -   **Start automatically when SQL Server Agent starts**

        -   **Start whenever the CPUs become idle**

        -   **Recurring**. Select this option if your new partitioned table updates with new information regularly.

        -   **One time**. This is the default selection.

    1. Select or clear the **Enabled** check box to enable or disable the schedule.

    1. If you select **Recurring**:

        1. Under **Frequency**, on the **Occurs** list, specify the frequency of occurrence:

            -   If you select **Daily**, in the **Recurs every** box, enter how often the job schedule repeats in days.

            -   If you select **Weekly**, in the **Recurs every** box, enter how often the job schedule repeats in weeks. Select the day or days of the week on which the job schedule is run.

            -   If you select **Monthly**, select either **Day** or **The**.

                -   If you select **Day**, enter both the date of the month you want the job schedule to run and how often the job schedule repeats in months. For example, if you want the job schedule to run on the 15th day of the month every other month, select **Day** and enter "15" in the first box and "2" in the second box. The largest number allowed in the second box is "99."

                -   If you select **The**, select the specific day of the week within the month that you want the job schedule to run and how often the job schedule repeats in months. For example, if you want the job schedule to run on the last weekday of the month every other month, select **Day**, select **last** from the first list and **weekday** from the second list, and then enter "2" in the last box. You can also select **first**, **second**, **third**, or **fourth**, as well as specific weekdays (for example: Sunday or Wednesday) from the first two lists. The largest number allowed in the last box is "99."

        1. Under **Daily frequency**, specify how often the job schedule repeats on the day the job schedule runs:

            -   If you select **Occurs once at**, enter the specific time of day when the job schedule should run in the **Occurs once at** box. Enter the hour, minute, and second of the day, as well as AM or PM.

            -   If you select **Occurs every**, specify how often the job schedule runs during the day chosen under **Frequency**. For example, if you want the job schedule to repeat every 2 hours during the day that the job schedule is run, select **Occurs every**, enter "2" in the first box, and then select **hour(s)** from the list. From this list you can also select **minute(s)** and **second(s)**. The largest number allowed in the first box is "100."

                 In the **Starting at** box, enter the time that the job schedule should start running. In the **Ending at** box, enter the time that the job schedule should stop repeating. Enter the hour, minute, and second of the day, as well as AM or PM.

        1. Under **Duration**, in **Start date**, enter the date that you want the job schedule to start running. Select **End date** or **No end date** to indicate when the job schedule should stop running. If you select **End date**, enter the date that you want to job schedule to stop running.

    1. If you select **One Time**, under **One-time occurrence**, in the **Date** box, enter the date that the job schedule will be run. In the **Time** box, enter the time that the job schedule will be run. Enter the hour, minute, and second of the day, as well as AM or PM.

    1. Under **Summary**, in **Description**, verify that all job schedule settings are correct.

    1. Select **OK**.

     After completing this page, select **Next**.

1. On the **Review Summary** page, under **Review your selections**, expand all available options to verify that all partition settings are correct. If everything is as expected, select **Finish**.

1. On the **Create Partition Wizard Progress** page, monitor status information about the actions of the Create Partition Wizard. Depending on the options that you selected in the wizard, the progress page might contain one or more actions. The top box displays the overall status of the wizard and the number of status, error, and warning messages that the wizard has received.

     The following options are available on the **Create Partition Wizard Progress** page:

     **Details**  
     Provides the action, status, and any messages that are returned from action taken by the wizard.

     **Action**  
     Specifies the type and name of each action.

     **Status**  
     Indicates whether the wizard action as a whole returned the value of **Success** or **Failure**.

     **Message**  
     Provides any error or warning messages that are returned from the process.

     **Report**  
     Creates a report that contains the results of the Create Partition Wizard. The options are **View Report**, **Save Report to File**, **Copy Report to Clipboard**, and **Send Report as Email**.

     **View Report**  
     Opens the **View Report** dialog box, which contains a text report of the progress of the Create Partition Wizard.

     **Save Report to File**  
     Opens the **Save Report As** dialog box.

     **Copy Report to Clipboard**  
     Copies the results of the wizard's progress report to the Clipboard.

     **Send Report as Email**  
     Copies the results of the wizard's progress report into an email message.

     When complete, select **Close**.

The **Create Partition Wizard** creates the partition function and scheme and then applies the partitioning to the specified table. To verify the table partitioning, in Object Explorer, right-click the table and select **Properties**. Select the **Storage** page. The page displays information such as the name of the partition function and scheme and the number of partitions.
