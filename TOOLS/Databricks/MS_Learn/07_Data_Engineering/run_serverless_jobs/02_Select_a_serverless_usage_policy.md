---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/run_serverless_jobs/02_Select_a_serverless_usage_policy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/run-serverless-jobs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run your Lakeflow Jobs with serverless compute for workflows - Select a serverless usage policy

[← Requirements + Create a job using serverless compute](<01_Requirements_Create_a_job_using_se.md>) · [Select a performance mode →](<03_Select_a_performance_mode.md>) · section 2/4 of [Run your Lakeflow Jobs with serverless compute for workflows](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Run Lakeflow Jobs on serverless compute for workflows: Azure Databricks manages and scales compute, with autoscaling and Photon enabled automatically.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/run-serverless-jobs](https://learn.microsoft.com/en-us/azure/databricks/jobs/run-serverless-jobs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Serverless usage policies allow your organization to apply custom tags on serverless usage for granular billing attribution.

If your workspace uses serverless usage policies to attribute serverless usage, you can select your job's serverless usage policy using the **Usage policy** setting in the job details UI. If you are only assigned to one serverless usage policy, the policy is automatically selected for your new jobs.

Note

After you've been assigned a serverless usage policy, your existing jobs are not automatically tagged with your policy. You must manually update existing jobs if you want to attach a policy to them.

For more on serverless usage policies, see [Attribute usage with serverless usage policies](<../../25_Administration/budget_policies.md>).
