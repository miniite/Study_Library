---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios/solution_template_delta_copy_with_control_tab/02_How_to_use_this_solution_template"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/13_Authoring_Deployment_and_Scenarios"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/solution-template-delta-copy-with-control-table"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Delta copy from a database with a control table - How to use this solution template

[← About this solution template](<01_About_this_solution_template.md>) · [overview ↑](<_index.md>) · section 2/2 of [Delta copy from a database with a control table](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/2)** - Learn how to use a solution template to incrementally copy new or updated rows only from a database with Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/solution-template-delta-copy-with-control-table](https://learn.microsoft.com/en-us/azure/data-factory/solution-template-delta-copy-with-control-table); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Explore the source table you that want to load, and define the high-watermark column that can be used to identify new or updated rows. The type of this column might be *datetime*, *INT*, or similar. This column's value increases as new rows are added. From the following sample source table (data_source_table), we can use the *LastModifytime* column as the high-watermark column.

    ```output
    PersonID	Name            LastModifytime
    1           aaaa            2017-09-01 00:56:00.000
    2           bbbb            2017-09-02 05:23:00.000
    3           cccc            2017-09-03 02:36:00.000
    4           dddd            2017-09-04 03:21:00.000
    5           eeee            2017-09-05 08:06:00.000
    6           fffffff         2017-09-06 02:23:00.000
    7           gggg            2017-09-07 09:01:00.000
    8           hhhh            2017-09-08 09:01:00.000
    9           iiiiiiiii       2017-09-09 09:01:00.000
    ```

2. Create a control table in SQL Server or Azure SQL Database to store the high-watermark value for delta data loading. In the following example, the name of the control table is *watermarktable*. In this table, *WatermarkValue* is the column that stores the high-watermark value, and its type is *datetime*.

    ```sql
    create table watermarktable
    (
    WatermarkValue datetime,
    );
    INSERT INTO watermarktable
    VALUES ('1/1/2010 12:00:00 AM')
    ```

3. Create a stored procedure in the same SQL Server or Azure SQL Database instance that you used to create the control table. The stored procedure is used to write the new high-watermark value to the external control table for delta data loading next time.

    ```sql
    CREATE PROCEDURE update_watermark @LastModifiedtime datetime
    AS

    BEGIN

        UPDATE watermarktable
        SET [WatermarkValue] = @LastModifiedtime 

    END
    ```

4. Go to the **Delta copy from Database** template. Create a **New** connection to the source database that you want to data copy from.

    ![Screenshot showing the creation of a new connection to the source table.](<../../_media/delta_copy_from_db_with_control_table_4_1aadb3.png>)

5. Create a **New** connection to the destination data store that you want to copy the data to.

    ![Screenshot showing the creation of a new connection to the destination table.](<../../_media/delta_copy_from_db_with_control_table_5_619375.png>)

6. Create a **New** connection to the external control table and stored procedure that you created in steps 2 and 3.

    ![Screenshot showing the creation of a new connection to the control table data store.](<../../_media/delta_copy_from_db_with_control_table_6_69db42.png>)

7. Select **Use this template**.
	
8. You see the available pipeline, as shown in the following example:
  
    ![Screenshot showing the pipeline.](<../../_media/delta_copy_from_db_with_control_table_8_924ed9.png>)

9. Select **Stored Procedure**. For **Stored procedure name**, choose **[dbo].[update_watermark]**. Select **Import parameter**, and then select **Add dynamic content**.  

    ![Screenshot showing where to set the stored procedure activity.](<../../_media/delta_copy_from_db_with_control_table_9_2caaed.png>)	

10. Write the content **\@{activity('LookupCurrentWaterMark').output.firstRow.NewWatermarkValue}**, and then select **Finish**.  

    ![Screenshot showing where to write the content for the parameters of the stored procedure.](<../../_media/delta_copy_from_db_with_control_table_10_9dbefb.png>)		 
	 
11. Select **Debug**, enter the **Parameters**, and then select **Finish**.

    ![Screenshot showing the Debug button.](<../../_media/DeltaCopyfromDB_with_ControlTable11_c9f9d5.png>)

12. Results similar to the following example are displayed:

    ![Screenshot showing the result of the pipeline run.](<../../_media/DeltaCopyfromDB_with_ControlTable12_c490ef.png>)

13. You can create new rows in your source table. Here is sample SQL language to create new rows:

    ```sql
    INSERT INTO data_source_table
    VALUES (10, 'newdata','9/10/2017 2:23:00 AM')

    INSERT INTO data_source_table
    VALUES (11, 'newdata','9/11/2017 9:01:00 AM')
    ```

14. To run the pipeline again, select **Debug**, enter the **Parameters**, and then select **Finish**.

    You will see that only new rows were copied to the destination.

15. (Optional:) If you select Azure Synapse Analytics as the data destination, you must also provide a connection to Azure Blob storage for staging, which is required by Azure Synapse Analytics Polybase. The template will generate a container path for you. After the pipeline run, check whether the container has been created in Blob storage.
    
    ![Screenshot showing where to configure Polybase.](<../../_media/DeltaCopyfromDB_with_ControlTable15_c95544.png>)

## Related content

- [Bulk copy from a database by using a control table with Azure Data Factory](<../solution_template_bulk_copy_with_control_tabl.md>)
- [Copy files from multiple containers with Azure Data Factory](<../solution_template_copy_files_multiple_contain.md>)
