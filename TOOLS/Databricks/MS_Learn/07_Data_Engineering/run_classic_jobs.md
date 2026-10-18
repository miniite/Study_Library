---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/run_classic_jobs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/run-classic-jobs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure classic compute for Lakeflow Jobs

**Learn page** · `best-practice` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/jobs/run-classic-jobs)

<!-- explainer:start -->
> **From Microsoft Learn** - Configure classic compute for Lakeflow Jobs: when to use jobs compute instead of all-purpose compute, the exceptions, and jobs-specific compute policies.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/run-classic-jobs](https://learn.microsoft.com/en-us/azure/databricks/jobs/run-classic-jobs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Classic jobs require you to create and configure classic compute resources that fit the needs of your data transformation scenarios.

Azure Databricks recommends serverless compute for most job workloads. Serverless compute manages all infrastructure and eliminates the need for specific compute configuration. See [Run your Lakeflow Jobs with serverless compute for workflows](<run_serverless_jobs/_index.md>).

If your workload is not supported on serverless, use the general classic compute best practices described in [Classic compute configuration best practices](<../18_Compute/cluster_config_best_practices/_index.md>), and review the jobs-specific guidance on this page.

Note

Structured Streaming workflows have specific configuration recommendations. See [Production considerations for Structured Streaming](<production_5d6866/_index.md>).

## Use jobs compute, not all-purpose compute

Azure Databricks recommends against using all-purpose compute for jobs for the following reasons:

- Azure Databricks bills for all-purpose compute at a different rate than jobs compute.
- Jobs compute terminates automatically after a job run is complete. All-purpose compute supports auto-termination, which is tied to inactivity rather than the end of a job run.
- All-purpose compute is often shared across teams of users. Jobs scheduled against all-purpose compute often have increased latency due to competition for compute resources.
- Many recommendations for optimizing jobs compute configuration are not appropriate for the type of ad-hoc queries and interactive workloads run on all-purpose compute.

### Limited exceptions

The following are use cases in which you might choose to use all-purpose compute for jobs:

- You are iteratively developing or testing new jobs. Start-up times for jobs compute can make iterative development tedious. All-purpose compute allows you to apply changes and run your job quickly.
- You have short-lived jobs that must be run frequently or on a specific schedule. There is no start-up time associated with the currently running all-purpose compute. Consider costs associated with idle time if using this pattern.

Serverless compute for jobs is the recommended substitute for most task types you might consider running against all-purpose compute.

## Use standard access mode

Databricks recommends using standard access mode for jobs. See [Access modes](<../18_Compute/configure/_index.md>).

When you create a new job in the UI, the compute access mode defaults to **Auto** unless a cluster policy or workspace configuration enforces a different access mode. Some workloads are not compatible with standard access mode. See [Standard compute requirements and limitations](<../18_Compute/standard_limitations/_index.md>).

If your job fails with a standard access mode compatibility error, and you have **Can Manage** or **Is Owner** permission on the job, and the job's cluster policy and compute permissions allow changing the access mode, edit the job's cluster configuration to use **Dedicated** access mode.

## Jobs-specific compute policies

Azure Databricks recommends that workspace admins define compute policies for jobs and enforce these policies for all users who configure jobs.

Azure Databricks provides a default policy configured for jobs. Admins can make this policy available to other workspace users. See [Job Compute](<../25_Administration/policy_families.md#jobs>).
