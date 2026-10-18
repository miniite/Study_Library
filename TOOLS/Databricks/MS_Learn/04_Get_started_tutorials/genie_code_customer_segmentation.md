---
id: "TOOLS/Databricks/MS_Learn/04_Get_started_tutorials/genie_code_customer_segmentation"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/04_Get_started_tutorials"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/getting-started/genie-code-customer-segmentation"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Customer segmentation with Genie Code

**Learn page** · `tutorial` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/getting-started/genie-code-customer-segmentation)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use Genie Code to run end-to-end customer segmentation in a Databricks notebook, from data profiling to K-means clustering.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/getting-started/genie-code-customer-segmentation](https://learn.microsoft.com/en-us/azure/databricks/getting-started/genie-code-customer-segmentation); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this tutorial, you use Genie Code to run end-to-end customer segmentation directly inside a Databricks notebook. Starting from a raw marketing campaign data set, Genie Code handles data profiling, feature engineering, K-means clustering, and persona generation — all from a single prompt.

## Requirements

- A Databricks workspace with Genie Code enabled.
- Partner-powered AI features enabled for both the account and workspace. See [Partner-powered AI features](<../11_Genie/partner_powered.md>).

## Step 1: Get the data set

For this tutorial, you use a marketing campaign data set.

1. Download the [Marketing Campaign data set](https://www.kaggle.com/datasets/rodsaldanha/arketing-campaign) from Kaggle.
2. Click ![New Icon](<../_media/create_icon_9d8a03_afdd6c.png>) **New > Add or upload data**.
3. Click **Create or modify a table**.
4. Click **browse** or drag and drop the downloaded file onto the drop zone.
5. Select the target catalog and schema in Unity Catalog.
6. (Optional) Edit the table name.
7. Click **Create table**.

## Step 2: Open a notebook

1. In the sidebar, click **New** and select **Notebook**.
2. Name the notebook **Marketing Campaign Data**.
3. Attach the notebook to compute or use serverless compute.

## Step 3: Launch Genie Code

Genie Code plans and runs complex tasks autonomously. It reads cell outputs, fixes errors, and adapts its approach based on results.

In the upper-right corner of the notebook, click ![Sparkle genie code icon.](<../_media/sparklegeniecodeicon_28f1d3_d802db.svg>) to open the Genie Code pane.

## Step 4: Submit your segmentation prompt

Segmentation analysis is commonly performed by clustering customers who have similar purchase patterns together. For example, segments might be based on income, demographics, or specific purchasing behaviors. One common approach is K-means clustering, a technique that automatically groups similar customers into distinct segments, called "clusters."

Tip

Tell [Genie Code](<../11_Genie/genie_code.md>) to do this for you:

```
Help me cluster my customers from my marketing campaign to profile them. I want to identify interesting segments that may be useful for marketing purposes.
```

Genie Code breaks down the prompt into steps and runs them:

1. **Understands context** — Genie Code reads your prompt and the current state of the notebook.
2. **Finds relevant data** — Genie Code searches Unity Catalog for relevant data assets and loads them for analysis.
3. **Generates and runs code** — Genie Code edits notebook cells following a standard data science workflow: importing libraries, preprocessing data, training the model, and visualizing results.
4. **Summarizes results** — Genie Code has a plain-language summary of what it found.

Genie Code asks for your approval before running code. Review each step and click **Allow**. You can also select **Allow in current chat** to approve all steps in the current conversation, or **Always allow** to skip future approval prompts.

## Step 5: Review the results

After Genie Code finishes, review the generated notebook cells and the summary in the Genie Code pane. The summary describes each identified customer segment, including demographic characteristics, purchase behavior, and suggestions for how to engage each group.

For example, Genie Code might identify segments like **Premium Loyalists** (high-income, frequent buyers) and **Bargain Seekers** (price-sensitive, promotion-driven).

![Customer segmentation analysis results in Genie Code.](<../_media/marking_analysis_genie_f1f9b1_7e0998.png>)

## Step 6: Refine with follow-up prompts

Use follow-up prompts to dig deeper into the analysis:

- `Are there any other clustering techniques we should consider?`
- `What happens if we increase the number of clusters?`
- `Filter to customers who have made a purchase in the last 90 days.`

Each follow-up prompt builds on the previous results without starting over.

![Marketing campaign data in a dashboard.](<../_media/marking_campaign_data_8fadc5_08bf0b.png>)

## Additional resources

- [Use Genie Code for data science](<../11_Genie/ds_agent.md>)
- [Tips to improve Genie Code responses](<../11_Genie/tips.md>)
- [Genie Code features and capabilities](<../11_Genie/features_capabilities.md>)
