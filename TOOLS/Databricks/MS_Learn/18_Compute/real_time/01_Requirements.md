---
id: "TOOLS/Databricks/MS_Learn/18_Compute/real_time/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/real-time"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakehouse Real-Time - Requirements

[← overview](<_index.md>) · [Size and scale a Lakehouse//RT warehouse →](<02_Size_and_scale_a_Lakehouse_RT_ware.md>) · section 1/5 of [Lakehouse Real-Time](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to use Lakehouse Real-Time (Lakehouse//RT), a serverless compute type that delivers subsecond SQL read queries on Unity Catalog tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/real-time](https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/real-time); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To use Lakehouse//RT, you must:

- Be in a [supported region](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#serverless-azure).
- Have the Lakehouse//RT Beta enabled in your workspace.

## Enable Lakehouse//RT in your workspace

Workspace admins can enable the Lakehouse//RT Beta in your workspace:

1. In your workspace menu (top-right corner), go to **Previews**.
2. Search for **Lakehouse RT**.
3. Enable the preview.

After you enable the preview, the **Real-Time** warehouse type becomes available in the SQL warehouse creation flow for your workspace.

## Create a Lakehouse//RT warehouse

To create a Lakehouse//RT warehouse:

1. Go to **Compute** > **SQL Warehouses** > **Create SQL Warehouse**.
2. Select **Real-Time**.
3. Select a **Query size**: **Small**, **Medium**, **Large**, or **X-Large**, depending on the performance your queries require.
4. Configure the **Autoscaling** to determine the maximum DBUs you can be billed per hour.
5. Set **Auto stop** to control when an idle warehouse stops.
6. Enter a name for the warehouse.
7. Click **Create**.

To assign permissions, grant **Can use**, **Can monitor**, or **Can manage** to users and groups, the same as a SQL warehouse.

Note

You cannot currently upgrade an existing SQL warehouse to Lakehouse//RT or downgrade an existing Lakehouse//RT warehouse to another warehouse type.
