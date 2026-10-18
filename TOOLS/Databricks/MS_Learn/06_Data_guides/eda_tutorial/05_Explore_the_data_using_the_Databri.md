---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/eda_tutorial/05_Explore_the_data_using_the_Databri"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/eda-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: EDA techniques using Databricks notebooks - Explore the data using the Databricks notebook output table

[← Clean the data](<04_Clean_the_data.md>) · [Explore and visualize the data using Python libraries →](<06_Explore_and_visualize_the_data_usi.md>) · section 5/7 of [Tutorial: EDA techniques using Databricks notebooks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Conduct exploratory data analysis (EDA) in a Azure Databricks notebook with Python: load and clean data, explore with the output table, and visualize trends.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/eda-tutorial](https://learn.microsoft.com/en-us/azure/databricks/notebooks/eda-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks provides built-in features to help you explore your data using the output table.

In a new cell, use `display(df)` to display the dataset as a table.

![Explore data using the Databricks notebook output table.](<../../_media/eda_display_df_cleaned_b59a34_b833fe.png>)

Using the output table, you can explore your data in several ways:

- [Search the data for a specific string or value](#search-the-data-for-a-specific-string-or-value)
- [Filter for specific conditions](#filter-for-specific-conditions)
- [Create visualizations using the dataset](#create-visualizations-using-the-dataset)

### Search the data for a specific string or value

Click the search icon on the top right of the table and enter your search.

![Search the table output for a value.](<../../_media/eda_table_search_bc01e5_94568a.png>)

### Filter for specific conditions

You can use built-in table filters to filter your columns for specific conditions. There are several ways to create a filter. See [Filter results](<../../20_Notebooks/notebook_outputs/01_Clear_notebook_state_and_outputs_R.md#filter-results>).

Tip

**Use Genie Code to create filters.** Click the filter icon in the top right corner of the table. Enter your filter condition. Genie Code automatically generates a filter for you.



### Create visualizations using the dataset

At the top of the output table, click **+** > **Visualization** to open the visualization editor.

![Add a visualization using the table output.](<../../_media/eda_add_visualization_607e42_645fc4.png>)

Select the visualization type and columns you'd like to visualize. The editor displays a preview of the chart based on your configuration. For example, the image below shows how to add multiple line charts to view the consumption of various renewable energy sources over time.

![Configure the visualization using the visualization editor.](<../../_media/eda_visualization_editor_3f1290_91c427.png>)

Click **Save** to add the visualization as a tab in the cell output.

See [Create a new visualization](<../visualizations.md#create-a-new-visualization>).
