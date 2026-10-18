---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_data_flow_delta_lake/04_Build_transformation_logic_in_the"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-data-flow-delta-lake"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transform data in delta lake using mapping data flows - Build transformation logic in the data flow canvas

[← Create a pipeline with a data flow activity](<03_Create_a_pipeline_with_a_data_flow.md>) · [overview ↑](<_index.md>) · section 4/4 of [Transform data in delta lake using mapping data flows](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - This tutorial provides step-by-step instructions for using data flows to transform and analyze data in delta lake
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-data-flow-delta-lake](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-data-flow-delta-lake); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You generate two data flows in this tutorial. The first data flow is a simple source to sink to generate a new Delta Lake from the movies CSV file. Lastly, you create the flow design that follows to update data in Delta Lake.

![Final flow](<../../_media/data_flow_tutorial_6_9af5e6.png>)

### Tutorial objectives

1. Use the MoviesCSV dataset source from the prerequisites, and form a new Delta Lake from it.
1. Build the logic to updated ratings for 1988 movies to '1'.
1. Delete all movies from 1950.
1. Insert new movies for 2021 by duplicating the movies from 1960.

### Start from a blank data flow canvas

1. Select the source transformation at the top of the data flow editor window, and then select **+ New** next to the **Dataset** property in the **Source settings** window:

   ![Screenshot showing where to add a new source dataset to the data flow.](<../../_media/add_new_source_dataset_171b98.png>)

1. Select _Azure Data Lake Storage Gen2_ from the **New dataset** window that appears, and then select **Continue**.

   ![Screenshot showing where to select Azure Data Lake Storage Gen2 from the New dataset window.](<../../_media/select_azure_data_lake_storage_gen2_2b18f8.png>)

1. Choose **DelimitedText** for the dataset type, and select **Continue** again.

   ![Screenshot showing where to select the format for the dataset.](<../../_media/select_dataset_format_92750d.png>)

1. Name the dataset “MoviesCSV”, and select **+ New** under **Linked service** to create a new linked service to the file.
1. Provide the details for your storage account created previously in the Prerequisites section, and browse and select the MoviesCSV file that you uploaded there.
1. After adding your linked service, select the **First row as header** checkbox, then select **OK** to add the source.
1. Navigate to the **Projection** tab of the data flow settings window, and then select **Detect data types**.
1. Now select the **+** after the Source in the data flow editor window, and scroll down to select **Sink** under the **Destination** section, adding a new sink to your data flow.

   ![Screenshot showing where to add a sink destination for the data flow.](<../../_media/add_sink_4edfdd.png>)

1. In the **Sink** tab for the sink settings that appear after the sink is added, select **Inline** for the **Sink type**, and then **Delta** for the **Inline dataset type**. Then select your Azure Data Lake Storage Gen2 for the **Linked service**.

   ![Screenshot showing the Sink details for an inline delta dataset.](<../../_media/select_sink_details_36898a.png>)

1. Choose a folder name in your storage container where you would like the service to create the Delta Lake.
1. Finally, navigate back the pipeline designer and select **Debug** to execute the pipeline in debug mode with just this data flow activity on the canvas. This generates your new Delta Lake in Azure Data Lake Storage Gen2.
1. Now, from the Factory Resources menu on the left of the screen, select **+** to add a new resource, and then select **Data flow**.

   ![Screenshot showing where to create a new data flow in the data factory.](<../../_media/new_data_flow_aff19e.png>)

1. As previously, select the MoviesCSV file again as a source and then select **Detect data types** again from the **Projection** tab.
1. This time, after creating the source, select the **+** in the data flow editor window, and add a Filter transformation to your source.

   ![Screenshot showing where to add a Filter condition to the data flow.](<../../_media/add_filter_ee0d11.png>)

1. Add a **Filter on** condition in the **Filter settings** window that only allows movie rows matching 1950, 1960, and 1988.

   ![Screenshot showing where to add a filter on the Year column for the dataset.](<../../_media/add_year_filter_ed7c1b.png>)

1. Now add a **Derived column** transformation to update ratings for each 1988 movie to '1'.

   ![Screenshot showing where to enter the expression for the derived column.](<../../_media/derived_column_content_dde6b8.png>)

1. `Update, insert, delete, and upsert` policies are created in the alter Row transform. Add an alter row transformation after your derived column.
1. Your alter row policies should look like this.

   ![Alter row](<../../_media/data_flow_tutorial_3_d0ba0a.png>)

1. Now that you set the proper policy for each alter row type, check that the proper update rules were set on the sink transformation

   ![Sink](<../../_media/data_flow_tutorial_4_caa82e.png>)

1. Here we're using the Delta Lake sink to your Azure Data Lake Storage Gen2 data lake and allowing inserts, updates, deletes.
1. Note that the key columns are a composite key made up of the Movie primary key column and year column. This is because we created fake 2021 movies by duplicating the 1960 rows. This avoids collisions when looking up the existing rows by providing uniqueness.

### Download completed sample

Here's a [sample solution for the Delta pipeline](https://github.com/kromerm/adfdataflowdocs/blob/master/sampledata/DeltaPipeline.zip) with a data flow for update/delete rows in the lake.

## Related content

Learn more about the [data flow expression language](<../../07_Mapping_Data_Flows_and_Transforms/data_transformation_functions.md>).
