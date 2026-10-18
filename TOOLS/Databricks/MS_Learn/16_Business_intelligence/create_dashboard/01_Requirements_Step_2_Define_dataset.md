---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/create_dashboard/01_Requirements_Step_2_Define_dataset"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/create-dashboard"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a dashboard - Requirements + Step 2. Define datasets

[← overview](<_index.md>) · [Step 4. Configure your visualization →](<02_Step_4_Configure_your_visualizatio.md>) · section 1/3 of [Create a dashboard](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Create and share AI/BI dashboards on Azure Databricks using the UI. Define the dataset using a SQL query or by choosing a Unity Catalog table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/create-dashboard](https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/create-dashboard); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

- You are logged into a Azure Databricks workspace.
- You have the Databricks SQL entitlement in that workspace.
- You have at least CAN USE access to one or more SQL warehouses.

## Step 1. Create a dashboard

Click ![New Icon](<../../_media/create_icon_9d8a03_afdd6c.png>) **New** in the sidebar and select **Dashboard**.

By default, your new dashboard is automatically named with its creation timestamp and stored in your `/Workspace/Users/<username>` directory.

The **Data** tab is for defining the underlying datasets used in your dashboard. This query accesses data from the **samples** catalog on Azure Databricks. The table includes publicly available taxicab data from New York City in 2016. Query results are limited to valid rides that are under 10 miles and cost less than fifty dollars.

1. Click the **Data** tab.
2. Click **Add SQL dataset**.
3. Paste the following query into the editor. Then click **Run** to return a collection of records.

   ```sql
    SELECT
     T.tpep_pickup_datetime,
     T.tpep_dropoff_datetime,
     T.fare_amount,
     T.pickup_zip,
     T.dropoff_zip,
     T.trip_distance,
     T.weekday,
     CASE
       WHEN T.weekday = 1 THEN 'Sunday'
       WHEN T.weekday = 2 THEN 'Monday'
       WHEN T.weekday = 3 THEN 'Tuesday'
       WHEN T.weekday = 4 THEN 'Wednesday'
       WHEN T.weekday = 5 THEN 'Thursday'
       WHEN T.weekday = 6 THEN 'Friday'
       WHEN T.weekday = 7 THEN 'Saturday'
       ELSE 'N/A'
     END AS day_of_week
   FROM
     (
       SELECT
         dayofweek(tpep_pickup_datetime) as weekday,
         *
       FROM
         `samples`.`nyctaxi`.`trips`
       WHERE
         trip_distance > 0
         AND trip_distance < 10
         AND fare_amount > 0
         AND fare_amount < 50
     ) T
   ORDER BY
     T.weekday
   ```
4. Inspect your results. The returned records appear in the **Result table** when the query is finished running.
5. Double click on the title to rename your dataset **Taxicab data**.

## Step 3. Add a visualization

To create your first visualization, complete the following steps:

1. Click the **Untitled page** tab.
2. Click ![Chart line icon.](<../../_media/chartlineicon_bc14e3_0f15b7.svg>) **Add a visualization** to add a visualization widget and use your mouse to place it on the canvas.

   
