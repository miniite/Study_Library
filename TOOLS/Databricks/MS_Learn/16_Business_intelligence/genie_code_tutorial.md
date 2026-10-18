---
id: "TOOLS/Databricks/MS_Learn/16_Business_intelligence/genie_code_tutorial"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/16_Business_intelligence"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/genie-code-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: What If analysis with Genie Code

**Learn page** · `tutorial` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/genie-code-tutorial)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use Genie Code to build an AI/BI dashboard for What If analysis, using avocado sales data to model how price changes affect volume and total sales.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/genie-code-tutorial](https://learn.microsoft.com/en-us/azure/databricks/dashboards/tutorials/genie-code-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Analysts are often asked to answer "What If" questions: what happens to volume and total sales if prices increase by 5%? What happens to customer traffic if store hours extend by 30 minutes?

This tutorial shows how to use Genie Code to build an AI/BI dashboard that enables interactive What If analysis. Using avocado sales data, you'll prompt Genie Code to create a dashboard that models how price changes affect weekly volume and total sales by computing price elasticities.



Genie Code responses are not deterministic, so your results might differ if you follow along.

## Requirements

To complete this tutorial, you need:

- Access to an AI/BI dashboard. See [Dashboards](<dashboards.md>).
- Genie Code enabled in your workspace. See [Use Genie Code for dashboard authoring](<../11_Genie/dashboard_agent.md>).
- The following Unity Catalog permissions: `CREATE TABLE` on the target schema, `USE SCHEMA` on the target schema, and `USE CATALOG` on the target catalog.

## Understand the approach

To model how prices affect volume and sales, this tutorial uses price elasticity. Elasticity measures the sensitivity of demand to price changes. For example:

- An elasticity of `-1` means that a 1% price increase leads to a 1% decrease in volume.
- A positive price change with low elasticity means demand is relatively stable regardless of price.

You'll prompt Genie Code to compute elasticities from the dataset and build a dashboard where users can input a price change percentage, select a region and avocado type, and instantly see the estimated impact on weekly sales and volume.

## Step 1: Upload the avocado dataset to Unity Catalog

This tutorial uses the Hass Avocado Board dataset, which contains weekly avocado sales, prices, and volume split by region across the US.

1. Download the [Avocado Prices dataset](https://www.kaggle.com/datasets/neuromusic/avocado-prices) from Kaggle.
2. Click ![New Icon](<../_media/create_icon_9d8a03_afdd6c.png>) **New > Add or upload data**.
3. Click **Create or modify a table**.
4. Click **browse** or drag and drop the downloaded file onto the drop zone.
5. Select the target catalog and schema in Unity Catalog. You must have `USE CATALOG` on the catalog and `USE SCHEMA` and `CREATE TABLE` on the schema.
6. (Optional) Edit the table name.
7. Click **Create table**.

## Step 2: Create a new dashboard

1. Click ![New Icon](<../_media/create_icon_9d8a03_afdd6c.png>) **New** in the sidebar and select **Dashboard**.
2. Enter a name for your dashboard, such as `Avocado What If Analysis`.

## Step 3: Open Genie Code

On the dashboard canvas, click the ![Sparkle genie code icon.](<../_media/sparklegeniecodeicon_28f1d3_d802db.svg>) Genie Code icon in the top-right corner to open Genie Code.

## Step 4: Submit your initial prompt

Tip

Tell [Genie Code](<../11_Genie/dashboard_agent.md>) to do this for you:

```
Help me understand the Avocado dataset. Specifically, I want to model what would happen if we raised or lowered prices for a particular region and type. Ideally, I could input a % change in price, a type of avocado, and a region into this model, and we could see the corresponding expected change in weekly sales and weekly total volume by computing the elasticities.
```

Tips for writing effective prompts:

- **Be precise about requirements.** Specify the exact inputs and outputs you want on the dashboard — in this case, inputs for price change percentage, avocado type, and region, and outputs for weekly sales and volume.
- **Describe the context.** Mention the dataset name (for example, "Avocado") so that Genie Code knows which data to search for in Unity Catalog.
- **Ask Genie Code for help.** If you're unfamiliar with a concept, ask Genie Code first. For example: "What are good approaches for modeling how price changes affect volume and total sales?"

## Step 5: Review how Genie Code builds the dashboard

After you submit the prompt, Genie Code follows an agentic loop to process your request:

1. **Understands context**: Genie Code reads your prompt and inspects the current dashboard context.
2. **Searches for data**: Genie Code searches for relevant data assets in Unity Catalog. It prioritizes metric views, then falls back to regular tables.
3. **Creates a data model**: For complex calculations like elasticity, Genie Code typically creates a SQL dataset with parameters rather than using custom calculations. It selects the approach best suited to your requirements.
4. **Builds the canvas**: Genie Code edits the dashboard canvas to arrange widgets, visualizations, and input controls.

This loop repeats until Genie Code reaches a complete result. The final dashboard includes parameter inputs for region and price change, and visualizations showing the estimated impact on weekly volume and total sales.

## Step 6: Refine the dashboard with follow-up prompts

After reviewing the initial output, use follow-up prompts to improve the dashboard:

- `Add some explanatory text so that users understand what to input and what they're looking at.`
- `Include a representation of model accuracy, such as an R² value.`
- `Add a section comparing elasticities, prices, and volume across different regions.`

Genie Code can also accept image uploads. If you want to share a screenshot of a particular visualization or external reference, attach it to your prompt for additional context.

![Section comparing prices and regions](<../_media/region_by_price_9f3ebd_cf6322.png>)

## Publish and share the dashboard

When you're satisfied with the dashboard, publish it to make it available to others. Published dashboards let users select a region and avocado type, enter a price change percentage, and instantly see the estimated impact on weekly volume and total sales.

To share the dashboard with your team:

1. Click **Publish** in the top-right corner to publish the latest version of the dashboard.
2. Click **Share** to grant access to specific users or groups.
3. (Optional) Set up a schedule to send the dashboard by email. See [Manage scheduled dashboard updates and subscriptions](<schedule_subscribe/_index.md>).

For more information about publishing and sharing options, see [Share a dashboard](<share/_index.md>).

## Additional resources

- [Use Genie Code for dashboard authoring](<../11_Genie/dashboard_agent.md>): Learn more about what Genie Code can do for dashboard authoring.
- [Create a dashboard](<create_dashboard/_index.md>): Build a dashboard manually using the UI.
- [Use query-based parameters](<query_based_params.md>): Set up query-based parameters for interactive filtering.
