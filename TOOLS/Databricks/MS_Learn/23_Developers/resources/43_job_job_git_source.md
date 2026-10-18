---
id: "TOOLS/Databricks/MS_Learn/23_Developers/resources/43_job_job_git_source"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Declarative Automation Bundles resources - job - job.git\_source

[← job - job.environments](<42_job_job_environments.md>) · [job - job.health →](<44_job_job_health.md>) · section 43/84 of [Declarative Automation Bundles resources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 43/84)** - Learn about resources supported by Declarative Automation Bundles and how to configure them.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/bundles/resources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**`Type: Map`**

Git repository configuration for job source code.

| Key | Type | Description |
| --- | --- | --- |
| `git_branch` | String | The name of the branch to be checked out and used by this job. This field cannot be specified in conjunction with `git_tag` or `git_commit`. |
| `git_commit` | String | Commit to be checked out and used by this job. This field cannot be specified in conjunction with `git_branch` or `git_tag`. |
| `git_provider` | String | Unique identifier of the service used to host the Git repository. The value is case insensitive. Valid values are `gitHub`, `bitbucketCloud`, `gitLab`, `azureDevOpsServices`, `gitHubEnterprise`, `bitbucketServer`, `gitLabEnterpriseEdition`. |
| `git_snapshot` | Map | Read-only state of the remote repository at the time the job was run. This field is only included on job runs. See [git\_snapshot](#job-git_source-git_snapshot). |
| `git_tag` | String | Name of the tag to be checked out and used by this job. This field cannot be specified in conjunction with `git_branch` or `git_commit`. |
| `git_url` | String | URL of the repository to be cloned by this job. |
| `sparse_checkout` | Map | Sparse checkout configuration for the Git repository. See [job.git\_source.sparse\_checkout](#job-git_source-sparse_checkout). *Added in Databricks CLI version 0.290.0* |

#### job.git\_source.sparse\_checkout

**`Type: Map`**

Sparse checkout configuration for the Git repository.

*Added in Databricks CLI version 0.290.0*

| Key | Type | Description |
| --- | --- | --- |
| `patterns` | Sequence | List of patterns to include for sparse checkout. *Added in Databricks CLI version 0.290.0* |

#### job.git\_source.git\_snapshot

**`Type: Map`**

Read-only commit information snapshot.

| Key | Type | Description |
| --- | --- | --- |
| `used_commit` | String | Commit that was used to execute the run. If `git_branch` was specified, this points to the HEAD of the branch at the time of the run; if `git_tag` was specified, this points to the commit the tag points to. |
