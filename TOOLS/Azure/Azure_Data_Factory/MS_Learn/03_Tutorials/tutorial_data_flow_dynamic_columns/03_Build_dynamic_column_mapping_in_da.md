---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_data_flow_dynamic_columns/03_Build_dynamic_column_mapping_in_da"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-data-flow-dynamic-columns"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dynamically set column names in data flows - Build dynamic column mapping in data flows

[← Create a pipeline with a data flow activity](<02_Create_a_pipeline_with_a_data_flow.md>) · [overview ↑](<_index.md>) · section 3/3 of [Dynamically set column names in data flows](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - This tutorial provides steps for dynamically setting column names in data flows
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-data-flow-dynamic-columns](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-data-flow-dynamic-columns); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For this tutorial, we're going to use a sample movies rating file and renaming a few of the fields in the source to a new set of target columns that can change over time. The datasets you'll create below should point to this movies CSV file in your Blob Storage or ADLS Gen2 storage account. [Download the movies file here](https://github.com/kromerm/adfdataflowdocs/blob/master/sampledata/moviesDB.csv) and store the file in your Azure storage account.

![Final flow](<../../_media/dynacols_1_ecb5fa.png>)

### Tutorial objectives

You'll learn how to dynamically set column names using a data flow

1. Create a source dataset for the movies CSV file.
1. Create a lookup dataset for a field mapping JSON configuration file.
1. Convert the columns from the source to your target column names.

### Start from a blank data flow canvas

First, let's set up the data flow environment for each of the mechanisms described below for landing data in ADLS Gen2.

1. Select on the source transformation and call it ```movies1```.
1. Select the new button next to dataset in the bottom panel.
1. Choose either Blob or ADLS Gen2 depending on where you stored the moviesDB.csv file from above.
1. Add a second source, which we'll use to source the configuration JSON file to look up field mappings.
1. Call this as ```columnmappings```.
1. For the dataset, point to a new JSON file that will store a configuration for column mapping. You can paste the into the JSON file for this tutorial example:
    ```
    [
    {"prevcolumn":"title","newcolumn":"movietitle"},
    {"prevcolumn":"year","newcolumn":"releaseyear"}
    ]
    ```

1. Set this source setting to ```array of documents```.
1. Add a third source and call it ```movies2```. Configure this exactly the same as ```movies1```.
   
### Parameterized column mapping

In this first scenario, you'll set output column names in your data flow by setting the column mapping based on matching incoming fields with a parameter that is a string array of columns and match each array index with the incoming column ordinal position. When executing this data flow from a pipeline, you'll be able to set different column names on each pipeline execution by sending in this string array parameter to the data flow activity.

![Parameters](<../../_media/dynacols_3_fc32d4.png>)

1. Go back to the data flow designer and edit the data flow created above.
1. Select on the parameters tab
1. Create a new parameter and choose string array data type
1. For the default value, enter ```['a','b','c']```
1. Use the top ```movies1``` source to modify the column names to map to these array values
1. Add a Select transformation. The Select transformation will be used to map incoming columns to new column names for output.
1. We're going to change the first three column names to the new names defined in the parameter
1. To do this, add three rule-based mapping entries in the bottom pane
1. For the first column, the matching rule will be ```position==1``` and the name will be ```$parameter1[1]```
1. Follow the same pattern for column 2 and 3
 
    ![Select transformation](<../../_media/dynacols_4_6b64b9.png>)

1. Select on the Inspect and Data Preview tabs of the Select transformation to view the new column name values ```(a,b,c)``` replace the original movie, title, genres column names
   
### Create a cached lookup of external column mappings

Next, we'll create a cached sink for a later lookup. The cache will read an external JSON configuration file that can be used to rename columns dynamically on each pipeline execution of your data flow.

1. Go back to the data flow designer and edit the data flow created above. Add a Sink transformation to the ```columnmappings``` source.
1. Set sink type to ```Cache```.
1. Under Settings, choose ```prevcolumn``` as the key column.

### Look up columns names from cached sink

Now that you've stored the configuration file contents in memory, you can dynamically map incoming column names to new outgoing column names.

1. Go back to the data flow designer and edit the data flow create above. Select on the ```movies2``` source transformation.
1. Add a Select transformation. This time, we'll use the Select transformation to rename column names based on the target name in the JSON configuration file that is being stored in the cached sink.
1. Add a rule-based mapping. For the Matching Condition, use this formula: ```!isNull(cachedSink#lookup(name).prevcolumn)```.
1. For the output column name, use this formula: ```cachedSink#lookup($$).newcolumn```.
1. What we've done is to find all column names that match the ```prevcolumn``` property from the external JSON configuration file and renamed each match to the new ```newcolumn``` name.
1. Select on the Data Preview and Inspect tabs in the Select transformation and you should now see the new column names from the external mapping file.

![Source 2](<../../_media/dynacols_2_656b70.png>)

## Related content

* The completed pipeline from this tutorial can be downloaded from [here](https://github.com/kromerm/adfdataflowdocs/blob/master/sampledata/DynaColsPipe.zip)
* Learn more about [data flow sinks](<../../07_Mapping_Data_Flows_and_Transforms/data_flow_sink/_index.md>).
