---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/create_dashboard/03_Step_7_Create_dashboard_filters"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/create-dashboard"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a dashboard - Step 7. Create dashboard filters

[← Step 4. Configure your visualization](<02_Step_4_Configure_your_visualizatio.md>) · [overview ↑](<_index.md>) · section 3/3 of [Create a dashboard](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Create and share AI/BI dashboards on Azure Databricks using the UI. Define the dataset using a SQL query or by choosing a Unity Catalog table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/create-dashboard](https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/create-dashboard); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use filters to make your dashboards interactive. In this step, you create filters on three fields.

### Create a date range filter

1. Click ![Filter icon.](<../../_media/filtericon_1da994_2884a6.svg>) **Add a filter (field/parameter)** to add a filter widget.
2. Click **Widget title** and enter **Date range** to retitle your filter.
3. From the **Filter** drop-down menu in the configuration panel, select **Date range picker**.
4. Click the ![New icon.](<../../_media/plusicon_83f045_936c65.svg>) plus icon next to the **Fields** menu. Click **tpep\_pickup\_datetime** from the drop-down menu.

#### Optional: Customize the date picker quick-select options with Genie Code

By default, a date range picker offers quick-select ranges from **Today** through **Last 365 days**. You can ask Genie Code for dashboard authoring to keep only the options you want. With the date range picker selected, open the Genie Code side pane, then enter the following prompt:

Tip

Tell Genie Code to do this for you:

```
Customize the quick options in the time range picker to only include the ones related to days.
```

The agent keeps the day-based ranges, such as **Today**, **Yesterday**, and **Last 7 days**, and removes the rest. To learn more, see [Filters and interactivity](<../../11_Genie/dashboard_agent.md#prompts-filters>).

### Create a single-select drop-down filter

1. Click ![Filter icon.](<../../_media/filtericon_1da994_2884a6.svg>) **Add a filter (field/parameter)** to add a filter widget.
2. Click **Widget title** and enter **Dropoff zip code** to retitle your filter.
3. From the **Filter** drop-down menu in the configuration panel, select **Single value**.
4. From the **Fields** menu, select **dropoff\_zip**.

### Clone a filter

1. Right-click on your **Dropoff zip code** filter. Then, click **Clone**.
2. Double-click on the title and enter **Pickup zip code** to retitle the cloned widget.
3. Click the ![Dash icon.](<../../_media/dashicon_496ec0_35870f.svg>) to remove the current field. Then, select **pickup\_zip** to filter on that field.

## Step 8. Resize and arrange charts and filters

Use your mouse to arrange and resize your charts and filters.

The following image shows one possible arrangement for this dashboard.

![3 filters take up the top two rows of the Canvas grid. 2 bar charts are stacked underneath. A scatterplot sits under  the two bar charts.](<../../_media/dashboard_tutorial_9e5976_95a112.png>)

## Step 9. Publish and share

While you develop a dashboard, your progress is saved as a draft. To create a clean copy for easy consumption, publish your dashboard.

1. Click **Publish** in the upper-right corner of the dashboard.
2. Click **Share with data permissions (default)**.
3. Click **Publish**. A **Sharing** dialog opens.
4. Add users, groups, or service principals that you want to share with. Set permission levels as appropriate. See [Share a dashboard](<../share/_index.md>) and [Dashboard ACLs](<../../26_Security_compliance/access_control/_index.md>) to learn more about permissions and rights.
5. Click **Copy link** and paste it in a new tab to go to your published dashboard.
