---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_data_flow_private/05_Build_transformation_logic_in_the"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-data-flow-private"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transform data securely by using mapping data flow - Build transformation logic in the data flow canvas

[← Create a pipeline with a data flow activity](<04_Create_a_pipeline_with_a_data_flow.md>) · [Run and monitor the data flow →](<06_Run_and_monitor_the_data_flow.md>) · section 5/6 of [Transform data securely by using mapping data flow](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - This tutorial provides step-by-step instructions for using Azure Data Factory to transform data with mapping data flows.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-data-flow-private](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-data-flow-private); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After you create your data flow, you'll be automatically sent to the data flow canvas. In this step, you'll build a data flow that takes the moviesDB.csv file in Data Lake Storage and aggregates the average rating of comedies from 1910 to 2000. You'll then write this file back to Data Lake Storage.

### Add the source transformation

In this step, you set up Data Lake Storage Gen2 as a source.

1. In the data flow canvas, add a source by selecting the **Add Source** box.

1. Name your source **MoviesDB**. Select **New** to create a new source dataset.

1. Select **Azure Data Lake Storage Gen2**, and then select **Continue**.

1. Select **DelimitedText**, and then select **Continue**.

1. Name your dataset **MoviesDB**. In the linked service drop-down, select **New**.

1. In the linked service creation screen, name your Data Lake Storage Gen2 linked service **ADLSGen2** and specify your authentication method. Then enter your connection credentials. In this tutorial, we're using **Account key** to connect to our storage account. 

1. Make sure you enable **Interactive authoring**. It might take a minute to be enabled.

    ![Screenshot that shows Interactive authoring.](<../../_media/interactive_authoring_3d6a74.png>)

1. Select **Test connection**. It should fail because the storage account doesn't enable access into it without the creation and approval of a private endpoint. In the error message, you should see a link to create a private endpoint that you can follow to create a managed private endpoint. An alternative is to go directly to the **Manage** tab and follow instructions in [this section](#create-a-managed-private-endpoint) to create a managed private endpoint.

1. Keep the dialog box open, and then go to your storage account.

1. Follow instructions in [this section](#approval-of-a-private-link-in-a-storage-account) to approve the private link.

1. Go back to the dialog box. Select **Test connection** again, and select **Create** to deploy the linked service.

1. On the dataset creation screen, enter where your file is located under the **File path** field. In this tutorial, the file moviesDB.csv is located in the container **sample-data**. Because the file has headers, select the **First row as header** check box. Select **From connection/store** to import the header schema directly from the file in storage. Select **OK** when you're finished.

    ![Screenshot that shows the source path.](<../../_media/source_file_path_e2d3f8.png>)

1. If your debug cluster has started, go to the **Data Preview** tab of the source transformation and select **Refresh** to get a snapshot of the data. You can use the data preview to verify your transformation is configured correctly.

    ![Screenshot that shows the Data Preview tab.](<../../_media/data_preview_bcdb23.png>)

#### Create a managed private endpoint

If you didn't use the hyperlink when you tested the preceding connection, follow the path. Now you need to create a managed private endpoint that you'll connect to the linked service you created.

1. Go to the **Manage** tab.

   > **Note**
   > The **Manage** tab might not be available for all Data Factory instances. If you don't see it, you can access private endpoints by selecting **Author** > **Connections** > **Private Endpoint**.

1. Go to the **Managed private endpoints** section.
1. Select **+ New** under **Managed private endpoints**.

    ![Screenshot that shows the Managed private endpoints New button.](<../../_media/new_managed_private_endpoint_4d8940.png>) 

1. Select the **Azure Data Lake Storage Gen2** tile from the list, and select **Continue**.
1. Enter the name of the storage account you created.
1. Select **Create**.
1. After a few seconds, you should see that the private link created needs an approval.
1. Select the private endpoint that you created. You can see a hyperlink that will lead you to approve the private endpoint at the storage account level.

    ![Screenshot that shows the Manage private endpoint pane.](<../../_media/manage_private_endpoint_4db226.png>) 

#### Approval of a private link in a storage account

1. In the storage account, go to **Private endpoint connections** under the **Settings** section.

1. Select the check box by the private endpoint you created, and select **Approve**.

    ![Screenshot that shows the private endpoint Approve button.](<../../_media/approve_private_endpoint_3be4af.png>)

1. Add a description, and select **yes**.
1. Go back to the **Managed private endpoints** section of the **Manage** tab in Data Factory.
1. After about a minute, you should see the approval appear for your private endpoint.

### Add the filter transformation

1. Next to your source node on the data flow canvas, select the plus icon to add a new transformation. The first transformation you'll add is a **Filter**.

    ![Screenshot that shows adding a filter.](<../../_media/add_filter_ed63c3.png>)
1. Name your filter transformation **FilterYears**. Select the expression box next to **Filter on** to open the expression builder. Here you'll specify your filtering condition.

    ![Screenshot that shows FilterYears.](<../../_media/filter_years_9fa890.png>)
1. The data flow expression builder lets you interactively build expressions to use in various transformations. Expressions can include built-in functions, columns from the input schema, and user-defined parameters. For more information on how to build expressions, see [Data flow expression builder](<../../07_Mapping_Data_Flows_and_Transforms/concepts_data_flow_expression_builder/_index.md>).

    * In this tutorial, you want to filter movies in the comedy genre that came out between the years 1910 and 2000. Because the year is currently a string, you need to convert it to an integer by using the `toInteger()` function. Use the greater than or equal to (>=) and less than or equal to (<=) operators to compare against the literal year values 1910 and 2000. Union these expressions together with the and (&&) operator. The expression comes out as:

        `toInteger(year) >= 1910 && toInteger(year) <= 2000`

    * To find which movies are comedies, you can use the `rlike()` function to find the pattern 'Comedy' in the column genres. Union the `rlike` expression with the year comparison to get:

        `toInteger(year) >= 1910 && toInteger(year) <= 2000 && rlike(genres, 'Comedy')`

    * If you have a debug cluster active, you can verify your logic by selecting **Refresh** to see the expression output compared to the inputs used. There's more than one right answer on how you can accomplish this logic by using the data flow expression language.

        ![Screenshot that shows the filter expression.](<../../_media/filter_expression_1a9e9b.png>)

    * Select **Save and finish** after you're finished with your expression.

1. Fetch a **Data Preview** to verify the filter is working correctly.

    ![Screenshot that shows the filtered Data Preview.](<../../_media/filter_data_f94738.png>)

### Add the aggregate transformation

1. The next transformation you'll add is an **Aggregate** transformation under **Schema modifier**.

    ![Screenshot that shows adding the aggregate.](<../../_media/add_aggregate_784495.png>)
1. Name your aggregate transformation **AggregateComedyRating**. On the **Group by** tab, select **year** from the drop-down box to group the aggregations by the year the movie came out.

    ![Screenshot that shows the aggregate group.](<../../_media/group_by_year_62d33e.png>)
1. Go to the **Aggregates** tab. In the left text box, name the aggregate column **AverageComedyRating**. Select the right expression box to enter the aggregate expression via the expression builder.

    ![Screenshot that shows the aggregate column name.](<../../_media/name_column_97d79b.png>)
1. To get the average of column **Rating**, use the ```avg()``` aggregate function. Because **Rating** is a string and ```avg()``` takes in a numerical input, we must convert the value to a number via the ```toInteger()``` function. This expression looks like:

    `avg(toInteger(Rating))`

1. Select **Save and finish** after you're finished.

    ![Screenshot that shows saving the aggregate.](<../../_media/save_aggregate_bbdc5f.png>)
1. Go to the **Data Preview** tab to view the transformation output. Notice only two columns are there, **year** and **AverageComedyRating**.

### Add the sink transformation

1. Next, you want to add a **Sink** transformation under **Destination**.

    ![Screenshot that shows adding a sink.](<../../_media/add_sink_1baea8.png>)
1. Name your sink **Sink**. Select **New** to create your sink dataset.

    ![Screenshot that shows creating a sink.](<../../_media/create_sink_7e7f0b.png>)
1. On the **New dataset** page, select **Azure Data Lake Storage Gen2** and then select **Continue**.

1. On the **Select format** page, select **DelimitedText** and then select **Continue**.

1. Name your sink dataset **MoviesSink**. For linked service, choose the same **ADLSGen2** linked service you created for source transformation. Enter an output folder to write your data to. In this tutorial, we're writing to the folder **output** in the container **sample-data**. The folder doesn't need to exist beforehand and can be dynamically created. Select the **First row as header** check box, and select **None** for **Import schema**. Select **OK**.

    ![Screenshot that shows the sink path.](<../../_media/sink_file_path_c46c32.png>)

Now you've finished building your data flow. You're ready to run it in your pipeline.
