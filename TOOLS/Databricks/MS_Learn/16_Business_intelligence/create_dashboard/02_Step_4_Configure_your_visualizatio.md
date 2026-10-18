---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/create_dashboard/02_Step_4_Configure_your_visualizatio"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/create-dashboard"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a dashboard - Step 4. Configure your visualization

[← Requirements + Step 2. Define datasets](<01_Requirements_Step_2_Define_dataset.md>) · [Step 7. Create dashboard filters →](<03_Step_7_Create_dashboard_filters.md>) · section 2/3 of [Create a dashboard](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Create and share AI/BI dashboards on Azure Databricks using the UI. Define the dataset using a SQL query or by choosing a Unity Catalog table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/create-dashboard](https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/create-dashboard); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When a visualization widget is selected, you can use the configuration panel on the right side of the screen to display your data. As shown in the following image, only one **Dataset** has been defined, and it is selected automatically.

![Configuration panel for a visualization](<../../_media/lakeview_config_panel_69feb4_64b41f.png>)

### Setup the X-axis

1. If necessary, select **Bar** from the **Visualization** drop-down menu.
2. Click the ![New icon.](<../../_media/plusicon_83f045_936c65.svg>) plus icon to choose the data presented along the **X-axis**. You can use the search bar to search for a field by name. Select **tpep\_dropoff\_datetime**.
3. Click the field name you selected to view additional configuration options.
   - As the **Scale Type**, select **Continuous**.
   - For the **Transform** selection, choose **HOURLY**.

### Setup the Y-axis

1. Click the ![New icon.](<../../_media/plusicon_83f045_936c65.svg>) plus icon next to the **Y-axis** to select the **fare\_amount** for the data presented along the y-axis.
2. Click the field name you selected to view additional configuration options.
   - As the **Scale Type**, select **Continuous**.
   - For the **Transform** selection, choose **AVG**.

Your chart should look like the follwong example:

![A chart configured with the provided specifications shows a bar chart with the axis titles "fare amount" and tpep_dropoff_datetime"](<../../_media/lakeview_ex_chart_cf4869_dd4add.png>)

#### Optional: Create visualizations with Genie Code

You can create visualizations using natural language with Genie Code.

To generate the same chart as above:

1. From an AI/BI dashboard, open the Genie Code side panel.
2. Type “Bar chart of average fare amount over hourly dropoff time”.

To create a dashboard using Genie Code, see [Use Genie Code for dashboard authoring](<../../11_Genie/dashboard_agent.md>).

## Step 5. Clone and modify a visualization

You can clone an existing chart to create a new visualization.

1. Right-click on your existing chart and then click **Clone**.
2. With your new chart selected, use the configuration panel to change the **X-axis** field to **tpep\_pickup\_datetime**. If necessary, choose **HOURLY** under the **Transform** type.
3. Use the **Color** selector to choose a new color for your new bar chart.

## Step 6. Create a scatterplot

Create a new scatterplot with colors differentiated by value. To create a scatterplot, complete the following steps:

1. Click the **Create a visualization** icon ![Chart line icon.](<../../_media/chartlineicon_bc14e3_0f15b7.svg>) to create a new visualization widget.
2. Configure your chart by making the following selections:

   - **Dataset**: **Taxicab data**
   - **Visualization**: **Scatter**
   - **X axis**: **trip\_distance**
   - **Y axis**: **fare\_amount**
   - **Color**: Click the ![New icon.](<../../_media/plusicon_83f045_936c65.svg>) plus icon > **day\_of\_week**

   Note

   After colors have been auto-assigned by category, you can change the color associated with a particular value by clicking on the color in the configuration panel.
