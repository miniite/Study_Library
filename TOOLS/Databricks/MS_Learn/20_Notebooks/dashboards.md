---
id: "TOOLS/Databricks/MS_Learn/20_Notebooks/dashboards"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/20_Notebooks"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/notebooks/dashboards"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Dashboards in Databricks notebooks

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/notebooks/dashboards)

<!-- explainer:start -->
> **From Microsoft Learn** - Build notebook dashboards and AI/BI dashboards from Databricks notebook cell outputs to publish and share graphs and visualizations across your organization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/notebooks/dashboards](https://learn.microsoft.com/en-us/azure/databricks/notebooks/dashboards); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can create dashboards from Databricks notebook cell outputs to publish graphs and visualizations and share them in a presentation format across your organization.

## Create or add to a dashboard

You create a dashboard by adding an item to it. There are two types of dashboards you can create from a notebook.

- **Notebook dashboard**: Notebook dashboards reformat your notebook into a presentation. The dashboard content is tied to the output of a notebook cell. You can share and schedule notebook dashboards as you would with any notebook.
- **AI/BI dashboard**: Databricks recommends AI/BI dashboards for creating and sharing dashboards across an organization. For more information about AI/BI dashboards, see [Dashboards](<../16_Business_intelligence/dashboards.md>).

To add a visualization or output results table to a dashboard, click the down arrow next to the tab name. Then, choose the dashboard type you want to build.

![Menu the shows buttons for adding visualization to dashboard](<../_media/viz_and_md_dashboard_menus_58c15d_f50305.png>)

### Create or add to a notebook dashboard

Note

Content in notebook dashboards are tied to the output of notebook cells. If you clear the cell output, the dashboard content is also cleared.

To create a notebook dashboard, use the following steps:

- Select **Add to notebook dashboard >**.
  - If you select **Add to new notebook dashboard**, the new dashboard is automatically displayed.
  - To add the plot to an existing dashboard, click the name of the dashboard. A checkmark appears to indicate that the plot is now on that dashboard. The dashboard is not automatically displayed. To go to the dashboard, click ![go to dashboard icon](<../_media/go_to_dashboard_icon_8feb29_9bafa6.png>) to the right of the dashboard name.

### Create or add to an AI/BI dashboard

Note

Only visualizations from SQL cells can be added to AI/BI dashboards.

To create an AI/BI dashboard, use the following steps:

1. Select **Add to dashboard**.
2. In the **Add to dashboard** dialog, select **Create a new dashboard** or **Add to existing dashboard**.

If you select **Create new dashboard**:

1. An automatically generated dashboard title is provided in the **Name** field. Enter a new name to rename the dashboard.
2. Select the widgets you want to appear on the dashboard.
3. Click **Create**.

If you select **Add to existing dashboard**:

1. Use the drop-down menu in the **Name** field to select the dashboard for your visualization.
2. Select the widgets that you want to include.
3. Click **Import**.

You can configure and edit visualizations on your dashboard's pages. You can access the queries associated with your visualizations in your dashboard's **Data** tab. The remaining instructions on this page pertain to notebook dashboards. To learn how to manage and share your AI/BI dashboard, see [Dashboards](<../16_Business_intelligence/dashboards.md>).

## Control size and placement of items on a notebook dashboard

- To resize an item, click ![corner resize icon on dashboard](<../_media/corner_icon_d7761a_1e0578.png>) at the lower-right corner and move your cursor until the item is the size you want.
- To move an item, click in the item and hold while you move your cursor.
- There are two layout options in the right panel, **Stack** and **Float**. **Stack** keeps the items neatly lined up on the dashboard. To move items around more freely, select **Float**.
- To add a name to a plot, move your cursor over the plot. A control panel ![dashboard item control panel](<../_media/control_panel_24cafe_ee9462.png>) appears on the right.
  - Select the Settings icon ![Gear fill icon.](<../_media/gearfillicon_099006_175f6b.svg>). The **Configure Dashboard Element** dialog appears.
  - In the dialog, click **Show Title**, enter a title for the plot, and click **Save**.
- To remove the item from the dashboard, move your cursor over the plot to display the control panel in the upper-right corner, and click ![Close small icon.](<../_media/closesmallicon_f60de8_3b856b.svg>).

## Add a title to a notebook dashboard

On the right panel, click ![Pencil icon.](<../_media/pencilicon_117838_43d742.svg>) to edit the dashboard title. Enter the new title for the dashboard. Click ![Save icon.](<../_media/saveicon_204d46_2cdd5a.svg>) to save the title.

## Navigate between a notebook dashboard and a notebook

In the top right of a notebook or notebook dashboard, click ![Dashboard icon.](<../_media/dashboardicon_57dc7a_544caa.svg>) to view all dashboards associated with the notebook. Click on a dashboard's name to switch to a view of that dashboard. Click **Notebook view** to switch back to the notebook editor.

To go from a dashboard directly to the notebook cell that created a plot, hover over the plot, then click ![New window icon.](<../_media/newwindowicon_94a5fe_ccd33b.svg>) on the right side.



## Present a notebook dashboard

To present a dashboard, click ![Fullscreen icon.](<../_media/fullscreenicon_d42f9c_f4b4f5.svg>) **Fullscreen**. To return to the interactive dashboard, click **Exit** in the upper-left corner or press the `Esc` key.

## Delete a notebook dashboard

To delete a dashboard, click **Delete this dashboard**.

## Create a scheduled job to refresh a notebook dashboard

Click **![Calendar icon.](<../_media/calendaricon_9f43c0_dc4457.svg>) Schedule** to create a scheduled job for the notebook that generates the dashboard plots. The job refreshes the dashboard at the specified interval. For details about scheduled jobs, see [Create and manage scheduled notebook jobs](<schedule_notebook_jobs.md>).

To view the dashboard with results from the latest scheduled run, click **![Dashboard icon.](<../_media/dashboardicon_57dc7a_544caa.svg>) Notebook and dashboard views** at the upper-right, then click **![Calendar icon.](<../_media/calendaricon_9f43c0_dc4457.svg>) View last successful run** next to the notebook dashboard. This dashboard view always shows the latest run results.

From the regular dashboard view, you can also click the link under **Last scheduled run** to see the latest run results.
