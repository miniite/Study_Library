---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/run_serverless_jobs/01_Requirements_Create_a_job_using_se"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/run-serverless-jobs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run your Lakeflow Jobs with serverless compute for workflows - Requirements + Create a job using serverless compute

[← overview](<_index.md>) · [Select a serverless usage policy →](<02_Select_a_serverless_usage_policy.md>) · section 1/4 of [Run your Lakeflow Jobs with serverless compute for workflows](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Run Lakeflow Jobs on serverless compute for workflows: Azure Databricks manages and scales compute, with autoscaling and Photon enabled automatically.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/run-serverless-jobs](https://learn.microsoft.com/en-us/azure/databricks/jobs/run-serverless-jobs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

- Your Azure Databricks workspace must have Unity Catalog enabled.
- Because serverless compute for workflows uses [standard access mode](<../../18_Compute/configure/10_Advanced_settings.md#access-modes>), your workloads must support this access mode.

- Your Databricks workspace must be in a [supported region](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#serverless-azure) for serverless compute.

Note

Because serverless compute for workflows ensures that sufficient resources are provisioned to run your workloads, you might experience increased startup times when running a job that requires large amounts of memory or includes many tasks.

Serverless compute is supported with the notebook, Python script, dbt, Python wheel, and JAR task types. By default, serverless compute is selected as the compute type when you create a job and add one of these supported task types.

![Create serverless task](<../../_media/create_serverless_job_ui_3b5eb6_bb1b9c.png>)

Databricks recommends using serverless compute for all job tasks. You can also specify different compute types for tasks in a job, which might be required if a task type is not supported by serverless compute for workflows.

To manage outbound network connections for your jobs, see [What is serverless egress control?](<../../26_Security_compliance/network_policies.md>)

## Configure an existing job to use serverless compute

You can switch an existing job to use serverless compute for supported task types when you edit the job. To switch to serverless compute, either:

- In the **Job details** side pane click **Swap** under **Compute**, click **New**, enter or update any settings, and click **Update**.
- Click ![Down Caret](<../../_media/down_caret_24da62_1374a9.png>) in the **Compute** drop-down menu and select **Serverless**.

![Switch task to serverless compute](<../../_media/swap_existing_to_serverless_e150e8_efaa21.png>)

## Schedule a notebook using serverless compute

In addition to using the Jobs UI to create and schedule a job using serverless compute, you can create and run a job that uses serverless compute directly from a Databricks notebook. See [Create and manage scheduled notebook jobs](<../../20_Notebooks/schedule_notebook_jobs.md>).
