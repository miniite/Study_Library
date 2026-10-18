---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/solution_template_migration_s3_azure/02_How_to_use_these_two_solution_temp"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/solution-template-migration-s3-azure"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate data from Amazon S3 to Azure Data Lake Storage Gen2 - How to use these two solution templates

[← About the solution templates](<01_About_the_solution_templates.md>) · [overview ↑](<_index.md>) · section 2/2 of [Migrate data from Amazon S3 to Azure Data Lake Storage Gen2](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - Learn how to use a solution template to migrate data from Amazon S3 by using an external control table to store a partition list on AWS S3 with Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/solution-template-migration-s3-azure](https://learn.microsoft.com/en-us/azure/data-factory/solution-template-migration-s3-azure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### For the template to migrate historical data from Amazon S3 to Azure Data Lake Storage Gen2

1. Create a control table in Azure SQL Database to store the partition list of AWS S3.

    > **Note**
    > The table name is s3_partition_control_table.
    > The schema of the control table is PartitionPrefix and SuccessOrFailure, where PartitionPrefix is the prefix setting in S3 to filter the folders and files in Amazon S3 by name, and SuccessOrFailure is the status of copying each partition: 0 means this partition has not been copied to Azure and 1 means this partition has been copied to Azure successfully.
    > There are 5 partitions defined in control table and the default status of copying each partition is 0.

    ```sql
    CREATE TABLE [dbo].[s3_partition_control_table](
        [PartitionPrefix] [varchar](https://learn.microsoft.com/en-us/azure/data-factory/255) NULL,
        [SuccessOrFailure] [bit] NULL
    )

    INSERT INTO s3_partition_control_table (PartitionPrefix, SuccessOrFailure)
    VALUES
    ('a', 0),
    ('b', 0),
    ('c', 0),
    ('d', 0),
    ('e', 0);
    ```

2. Create a Stored Procedure on the same Azure SQL Database for control table.

    > **Note**
    > The name of the Stored Procedure is sp_update_partition_success. It will be invoked by SqlServerStoredProcedure activity in your ADF pipeline.

    ```sql
    CREATE PROCEDURE [dbo].[sp_update_partition_success] @PartPrefix varchar(255)
    AS
    BEGIN

        UPDATE s3_partition_control_table
        SET [SuccessOrFailure] = 1 WHERE [PartitionPrefix] = @PartPrefix
    END
    GO
    ```

3. Go to the **Migrate historical data from AWS S3 to Azure Data Lake Storage Gen2** template. Input the connections to your external control table, AWS S3 as the data source store and Azure Data Lake Storage Gen2 as the destination store. Be aware that the external control table and the stored procedure are reference to the same connection.

    ![Screenshot that shows the Migrate historical data from AWS S3 to Azure Data Lake Storage Gen2 template.](<../../_media/historical_migration_s3_azure_1_cbfea7.png>)

4. Select **Use this template**.

    ![Screenshot that highlights the Use this template button.](<../../_media/historical_migration_s3_azure_2_8ebddb.png>)

5. You see the 2 pipelines and 3 datasets were created, as shown in the following example:

    ![Screenshot that shows the two pipelines and three datasets that were created by using the template.](<../../_media/historical_migration_s3_azure_3_0173f1.png>)

6. Go to the "BulkCopyFromS3" pipeline and select **Debug**, enter the **Parameters**. Then, select **Finish**.

    ![Screenshot that shows where to select Debug and enter the parameters before you select Finish.](<../../_media/historical_migration_s3_azure_4_14674a.png>)

7. You see results that are similar to the following example:

    ![Screenshot that shows the returned results.](<../../_media/historical_migration_s3_azure_5_7d0444.png>)

### For the template to copy changed files only from Amazon S3 to Azure Data Lake Storage Gen2

1. Create a control table in Azure SQL Database to store the partition list of AWS S3.

    > **Note**
    > The table name is s3_partition_delta_control_table.
    > The schema of the control table is PartitionPrefix, JobRunTime and SuccessOrFailure, where PartitionPrefix is the prefix setting in S3 to filter the folders and files in Amazon S3 by name, JobRunTime is the datetime value when copy jobs run, and SuccessOrFailure is the status of copying each partition: 0 means this partition has not been copied to Azure and 1 means this partition has been copied to Azure successfully.
    > There are 5 partitions defined in control table. The default value for JobRunTime can be the time when one-time historical data migration starts. ADF copy activity will copy the files on AWS S3 which have been last modified after that time. The default status of copying each partition is 1.

    ```sql
    CREATE TABLE [dbo].[s3_partition_delta_control_table](
        [PartitionPrefix] [varchar](https://learn.microsoft.com/en-us/azure/data-factory/255) NULL,
        [JobRunTime] [datetime] NULL,
        [SuccessOrFailure] [bit] NULL
        )

    INSERT INTO s3_partition_delta_control_table (PartitionPrefix, JobRunTime, SuccessOrFailure)
    VALUES
    ('a','1/1/2019 12:00:00 AM',1),
    ('b','1/1/2019 12:00:00 AM',1),
    ('c','1/1/2019 12:00:00 AM',1),
    ('d','1/1/2019 12:00:00 AM',1),
    ('e','1/1/2019 12:00:00 AM',1);
    ```

2. Create a Stored Procedure on the same Azure SQL Database for control table.

    > **Note**
    > The name of the Stored Procedure is sp_insert_partition_JobRunTime_success. It will be invoked by SqlServerStoredProcedure activity in your ADF pipeline.

    ```sql
    CREATE PROCEDURE [dbo].[sp_insert_partition_JobRunTime_success] @PartPrefix varchar(255), @JobRunTime datetime, @SuccessOrFailure bit
    AS
    BEGIN
        INSERT INTO s3_partition_delta_control_table (PartitionPrefix, JobRunTime, SuccessOrFailure)
        VALUES
            (@PartPrefix,@JobRunTime,@SuccessOrFailure)
    END
    GO
    ```

3. Go to the **Copy delta data from AWS S3 to Azure Data Lake Storage Gen2** template. Input the connections to your external control table, AWS S3 as the data source store and Azure Data Lake Storage Gen2 as the destination store. Be aware that the external control table and the stored procedure are reference to the same connection.

    ![Create a new connection](<../../_media/delta_migration_s3_azure_1_168e5d.png>)

4. Select **Use this template**.

    ![Use this template](<../../_media/delta_migration_s3_azure_2_488f05.png>)

5. You see the 2 pipelines and 3 datasets were created, as shown in the following example:

    ![Review the pipeline](<../../_media/delta_migration_s3_azure_3_6e42c5.png>)

6. Go the "DeltaCopyFromS3" pipeline and select **Debug**, and enter the **Parameters**. Then, select **Finish**.

    ![Click **Debug**](<../../_media/delta_migration_s3_azure_4_64c501.png>)

7. You see results that are similar to the following example:

    ![Review the result](<../../_media/delta_migration_s3_azure_5_fbffb4.png>)

8. You can also check the results from the control table by a query *"select * from s3_partition_delta_control_table"*, you will see the output similar to the following example:

    ![Screenshot that shows the results from the control table after you run the query.](<../../_media/delta_migration_s3_azure_6_96f44d.png>)

## Related content

- [Copy files from multiple containers](<../solution_template_copy_files_multiple_contain.md>)
- [Move files](<../solution_template_move_files.md>)
