---
id: "TOOLS/Databricks/MS_Learn/25_Administration/serverless_billing/02_Find_a_job_or_notebook_in_the_UI"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/serverless-billing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor the cost of serverless compute - Find a job or notebook in the UI

[← Additional features billed as serverless](<01_Additional_features_billed_as_serv.md>) · [Use alerts to track serverless spend →](<03_Use_alerts_to_track_serverless_spe.md>) · section 2/4 of [Monitor the cost of serverless compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to analyze the billable usage system to monitor the cost of serverless compute.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/serverless-billing](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/serverless-billing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To find a job or notebook in the UI based on a billing record, copy the `usage_metadata.job_id` or `usage_metadata.notebook_id` value from the usage record. These IDs are immutable and can be used even if the job name or notebook path changes.

To find a job in the UI based on its `job_id`:

1. Copy the `job_id` from the usage record. For this example, assume the ID is `700809544510906`.
2. Navigate to the **Jobs & Pipelines** UI in the same Azure Databricks workspace as the job.
3. Select the **Accessible by me** filter.
4. Paste the ID (**700809544510906**) into the **Filter jobs** search bar.

To find a notebook in the UI based on its `notebook_id`, use the following instructions:

1. Copy the `notebook_id` from the usage record. For this example, assume the ID is `700809544510906`.
2. Navigate to the **Workspaces** UI in the same Azure Databricks workspace as the notebook.
3. Click any notebook in the list.
4. After you've opened the notebook, examine the URL in the browser address bar. It should look like `https://<databricks-account-url>/?o=<workspace-ID>#notebook/<notebook ID>/command/<command ID>`.
5. In the browser address bar, replace the notebook ID with the ID you copied in the first step, then delete everything after the notebook ID. It should look like `https://<databricks-account-url>/?o=<workspace ID>#notebook/700809544510906`.
6. After you open the notebook, you can click the **Share** button to view the notebook owner.
