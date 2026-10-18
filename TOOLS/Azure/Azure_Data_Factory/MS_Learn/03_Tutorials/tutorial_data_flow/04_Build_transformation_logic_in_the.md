---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_data_flow/04_Build_transformation_logic_in_the"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-data-flow"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Transform data using mapping data flows - Build transformation logic in the data flow canvas

[← Create a pipeline with a Data Flow activity](<03_Create_a_pipeline_with_a_Data_Flow.md>) · [Running and monitoring the Data Flow →](<05_Running_and_monitoring_the_Data_Fl.md>) · section 4/5 of [Tutorial: Transform data using mapping data flows](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - This tutorial provides step-by-step instructions for using Azure Data Factory to transform data with mapping data flow
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-data-flow](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-data-flow); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this step, you build a data flow that takes the moviesDB.csv in ADLS storage and aggregates the average rating of comedies from 1910 to 2000. You then write this file back to the ADLS storage.

1. In the panel below the canvas, go to the **Settings** of your data flow activity and select **New**, located beside data flow field. This opens the dataflow canvas.

    ![Screenshot showing how to open the data flow editor from the pipeline editor.](<../../_media/open_data_flow_from_pipeline_a777ce.png>)

1. In the **Properties** pane under **General**, name your data flow: **TransformMovies**.

1. In the data flow canvas, add a source by selecting the **Add Source** box.

    ![Screenshot that shows the Add Source box.](<../../_media/dataflow_e1673c.png>)

1. Name your source **MoviesDB**. Select **New** to create a new source dataset.

    ![Screenshot that shows where you select New after you name your source.](<../../_media/dataflow_source_779b55.png>)

1. Choose **Azure Data Lake Storage Gen2**. Select Continue.

    ![Screenshot that shows where is the Azure Data Lake Storage Gen2 tile.](<../../_media/select_adls_208218.png>)

1. Choose **DelimitedText**. Select Continue.

    ![Screenshot that shows the DelimitedText tile.](<../../_media/select_delimited_4c124f.png>)

1. Name your dataset **MoviesDB**. In the linked service dropdown, choose **New**.

    ![Screenshot that shows the Linked service dropdown list.](<../../_media/new_linked_service_6472f1.png>)

1. In the linked service creation screen, name your ADLS gen2 linked service **ADLSGen2** and specify your authentication method. Then enter your connection credentials. In this tutorial, we're using Account key to connect to our storage account. You can select **Test connection** to verify your credentials were entered correctly. Select Create when finished.

    ![Screenshot of the pane to create a new linked service for Azure Data Lake Storage.](<../../_media/create_linked_service_2ea938.png>)

1. Once you're back at the dataset creation screen, enter where your file is located under the **File path** field. In this tutorial, the file moviesDB.csv is located in container sample-data. As the file has headers, check **First row as header**. Select **From connection/store** to import the header schema directly from the file in storage. Select OK when done.

    ![Screenshot of the pane to create a dataset.](<../../_media/source_linked_service_8ee067.png>)

1. If your debug cluster has started, go to the **Data Preview** tab of the source transformation and select **Refresh** to get a snapshot of the data. You can use data preview to verify your transformation is configured correctly.

    ![Screenshot that shows where you can preview your data to verify your transformation is configured correctly.](<../../_media/dataflow_first_preview_6be415.png>)

1. Next to your source node on the data flow canvas, select the plus icon to add a new transformation. The first transformation you're adding is a **Filter**.

    ![Screenshot of the data flow canvas.](<../../_media/dataflow_add_filter_13acbc.png>)

1. Name your filter transformation **FilterYears**. Select the expression box next to **Filter on** and then **Open expression builder**. Here you specify your filtering condition.

    ![Screenshot that shows the Filter on expression box.](<../../_media/filter_fe08b4.png>)

1. The data flow expression builder lets you interactively build expressions to use in various transformations. Expressions can include built-in functions, columns from the input schema, and user-defined parameters. For more information on how to build expressions, see [Data Flow expression builder](<../../07_Mapping_Data_Flows_and_Transforms/concepts_data_flow_expression_builder/_index.md>).

    In this tutorial, you want to filter movies of genre comedy that came out between the years 1910 and 2000. As year is currently a string, you need to convert it to an integer using the `toInteger()` function. Use the greater than or equals to (>=) and less than or equals to (<=) operators to compare against literal year values 1910 and 2000. Union these expressions together with the and (&&) operator. The expression comes out as:

    `toInteger(year) >= 1910 && toInteger(year) <= 2000`

    To find which movies are comedies, you can use the `rlike()` function to find pattern 'Comedy' in the column genres. Union the `rlike` expression with the year comparison to get:

    `toInteger(year) >= 1910 && toInteger(year) <= 2000 && rlike(genres, 'Comedy')`

    If you have a debug cluster active, you can verify your logic by selecting **Refresh** to see expression output compared to the inputs used. There's more than one right answer on how you can accomplish this logic using the data flow expression language.

    ![Screenshot of the filter expression builder.](<../../_media/filter_espression_builder_c8a0d2.png>)

    Select **Save and Finish** once you're done with your expression.

1. Fetch a **Data Preview** to verify the filter is working correctly.

    ![Screenshot that shows the Data Preview that you fetched.](<../../_media/filter_data_preview_321028.png>)

1. The next transformation you'll add is an **Aggregate** transformation under **Schema modifier**.

    ![Screenshot that shows the Aggregate schema modifier.](<../../_media/aggregate_0253c3.png>)

1. Name your aggregate transformation **AggregateComedyRatings**. In the **Group by** tab, select **year** from the dropdown to group the aggregations by the year the movie came out.

    ![Screenshot that shows the year option in the Group by tab under Aggregate Settings.](<../../_media/aggregate_step_f464ce.png>)

1. Go to the **Aggregates** tab. In the left text box, name the aggregate column **AverageComedyRating**. Select the right expression box to enter the aggregate expression via the expression builder.

    ![Screenshot that shows the year option in the Aggregates tab under Aggregate Settings.](<../../_media/aggregate_function_c933ad.png>)

1. To get the average of column **Rating**, use the ```avg()``` aggregate function. As **Rating** is a string and ```avg()``` takes in a numerical input, we must convert the value to a number via the ```toInteger()``` function. This is expression looks like:

    `avg(toInteger(Rating))`

    Select **Save and Finish** when done.

    ![Screenshot that shows the saved expression.](<../../_media/aggregate_finished_function_09649f.png>)

1. Go to the **Data Preview** tab to view the transformation output. Notice only two columns are there, **year** and **AverageComedyRating**.

    ![Screenshot that shows the aggregate preview.](<../../_media/average_comedy_rating_preview_a63c6e.png>)

1. Next, you want to add a **Sink** transformation under **Destination**.

    ![Screenshot that shows where to add a sink transformation under Destination.](<../../_media/create_sink_step_b791f9.png>)

1. Name your sink **Sink**. Select **New** to create your sink dataset.

    ![Screenshot that shows where you can name your sink and create a new sink dataset.](<../../_media/select_sink_linked_service_5b190e.png>)

1. Choose **Azure Data Lake Storage Gen2**. Select Continue.

    ![Screenshot that shows the Azure Data Lake Storage Gen2 tile you can choose.](<../../_media/select_adls_208218.png>)

1. Choose **DelimitedText**. Select Continue.

    ![Screenshot of the pane to select a dataset type.](<../../_media/select_delimited_4c124f.png>)

1. Name your sink dataset **MoviesSink**. For linked service, choose the ADLS gen2 linked service you created in step 6. Enter an output folder to write your data to. In this tutorial, we're writing to folder 'output' in container 'sample-data'. The folder doesn't need to exist beforehand and can be dynamically created. Set **First row as header** as true and select **None** for **Import schema**. Select Finish.

    ![Screenshot of the sink creation page with first row as header selected.](<../../_media/sink_properties_b841e0.png>)

Now you've finished building your data flow. You're ready to run it in your pipeline.
