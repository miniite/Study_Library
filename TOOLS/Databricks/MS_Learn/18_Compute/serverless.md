---
id: "TOOLS/Databricks/MS_Learn/18_Compute/serverless"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to serverless compute

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about serverless compute for notebooks, workflows, and Lakeflow pipelines in Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/](https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page explains how to connect to and use serverless compute for notebooks, workflows, and Lakeflow pipelines in Azure Databricks.

## What is serverless compute?

Serverless compute is an Azure Databricks-managed service that allows users to quickly connect to on-demand computing resources for notebooks, workflows, and Lakeflow pipelines.

When you choose to use serverless compute, you can run workloads without provisioning any compute resources in your cloud account. Instead, Databricks automatically allocates and manages the necessary compute resources. This speeds up start-up and scaling times, minimizes idle time, and reduces the need to manage compute resources.

Serverless workloads are protected by multiple layers of security and are designed to be enterprise-ready. For more information, see [Databricks serverless security](https://www.databricks.com/trust/security-features/serverless-security).

Note

Serverless compute is available by default in most workspaces and does not require enablement. Workspaces that have Unity Catalog enabled and are in a [supported region](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#serverless-azure) automatically have access to serverless compute. See [Serverless compute requirements](#requirements) for the full list of requirements.

Other Azure Databricks features, such as serverless SQL warehouses, model serving, and AI features, use serverless infrastructure independently and have their own configuration paths. This page covers serverless compute for notebooks, workflows, and Lakeflow pipelines only.

## Use serverless compute for your workloads

Use the following pages to learn how to configure workloads to use serverless compute:

- [Serverless notebooks](<notebooks.md>)
- [Shared Serverless for Git Folders](<git_folder_serverless.md>) (Beta)
- [Serverless jobs](<../07_Data_Engineering/run_serverless_jobs/_index.md>)
- [Serverless Lakeflow pipelines](<../07_Data_Engineering/serverless.md>)
- [Streaming on serverless compute](<streaming/_index.md>)

- [AI Runtime](<../15_Machine_learning/ai_runtime.md>) (Preview)
- [Guides for AI Runtime](<../15_Machine_learning/guides.md>)

## Other features that use serverless infrastructure

Many Azure Databricks features run on serverless infrastructure but are configured and managed separately from serverless compute for notebooks, jobs, and Lakeflow pipelines. For example:

- [Serverless SQL warehouses](<sql_warehouse.md#what-is-serverless-sql>)
- [Databricks Model Training - forecasting](<../15_Machine_learning/serverless_forecasting.md>)
- [Data quality monitoring](<../27_Unity_Catalog/data_quality_monitoring.md>)
- [Predictive optimization](<../21_Tables/predictive_optimization/_index.md>)

## Serverless compute requirements

Serverless compute is available by default in most workspaces. No manual enablement steps are required.

To access serverless compute, your workspace must meet the following requirements:

- Must have Unity Catalog enabled.
- Must be in a supported region for serverless compute. See [Serverless availability](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#serverless-azure).

If your workspace meets these requirements, serverless compute is already available. Legacy workspaces that are not enabled for Unity Catalog do not have access to serverless compute. See [Upgrade an Azure Databricks workspace to Unity Catalog](<../27_Unity_Catalog/upgrade/_index.md>).

## Serverless compute limitations

For a list of limitations, see [Serverless compute limitations](<limitations/_index.md>).

## Frequently asked questions (FAQ)

- [How are releases rolled out?](#how-are-releases-rolled-out)
- [How do I determine which serverless version I am running?](#how-do-i-determine-which-serverless-version-i-am-running)
- [How do I estimate costs for serverless?](#how-do-i-estimate-costs-for-serverless)
- [How do I analyze DBU usage for a specific workload?](#how-do-i-analyze-dbu-usage-for-a-specific-workload)
- [Is there a delay between when you run a job or query and the appearance of charges on the billable usage system table?](#is-there-a-delay-between-when-you-run-a-job-or-query-and-the-appearance-of-charges-on-the-billable-usage-system-table)
- [Why do I see billing records for serverless jobs even though I haven't run serverless workloads?](#why-do-i-see-billing-records-for-serverless-jobs-even-though-i-havent-run-serverless-workloads)
- [Does serverless compute support private repos?](#does-serverless-compute-support-private-repos)
- [How do I install libraries for my job tasks?](#how-do-i-install-libraries-for-my-job-tasks)
- [Can I connect to custom data sources?](#can-i-connect-to-custom-data-sources)
- [How does the serverless compute plane networking work?](#how-does-the-serverless-compute-plane-networking-work)
- [Can I configure serverless compute for jobs with Declarative Automation Bundles?](#can-i-configure-serverless-compute-for-jobs-with-declarative-automation-bundles)
- [How do I run my serverless workload from my local development machine or from my data application?](#how-do-i-run-my-serverless-workload-from-my-local-development-machine-or-from-my-data-application)

### How are releases rolled out?

Serverless compute is a *versionless* product, which means that Databricks automatically upgrades the serverless compute runtime to support enhancements and upgrades to the platform. All users get the same updates, rolled out over a short period of time.

### How do I determine which serverless version I am running?

Serverless workloads always run on the latest runtime version. See [Release notes](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/#release-notes) for the most recent version.

### How do I estimate costs for serverless?

Databricks recommends running and benchmarking a representative or specific workload and then analyzing the billing system table. See [Billable usage system table reference](<../25_Administration/billing/_index.md>).

### How do I analyze DBU usage for a specific workload?

To see the cost for a specific workload, query the `system.billing.usage` system table. See [Monitor the cost of serverless compute](<../25_Administration/serverless_billing/_index.md>) for sample queries and to download our cost observability dashboard.

### Is there a delay between when you run a job or query and the appearance of charges on the billable usage system table?

Yes, there could be up to a 24-hour delay between when you run a workload and its usage being reflected in the billable usage system table.

### Why do I see billing records for serverless jobs even though I haven't run serverless workloads?

[Data quality monitoring](<../27_Unity_Catalog/data_quality_monitoring.md>) and [predictive optimization](<../21_Tables/predictive_optimization/_index.md>) run on serverless infrastructure and are billed under the serverless jobs SKU. These features are managed separately from serverless compute for notebooks, workflows, and Lakeflow pipelines.

### Does serverless compute support private repos?

Repositories can be private or require authentication. For security reasons, a pre-signed URL is required when accessing authenticated repositories.

### How do I install libraries for my job tasks?

Databricks recommends using environments to install and manage libraries for your jobs. See [Configure environment for job tasks](<dependencies/_index.md>).

### Can I connect to custom data sources?

No, only sources that use Lakehouse Federation are supported. See [Supported data sources](<../06_Data_guides/database_federation/_index.md>).

### How does the serverless compute plane networking work?

Serverless compute resources run in the serverless compute plane, which is managed by Azure Databricks. For more details on the network and architecture, see [Serverless compute plane networking](<../26_Security_compliance/serverless_network_security.md>).

### Can I configure serverless compute for jobs with Declarative Automation Bundles?

Yes, Declarative Automation Bundles can be used to configure jobs that use serverless compute. See [Job that uses serverless compute](<../23_Developers/examples_aa3d9c/_index.md>).

### How do I run my serverless workload from my local development machine or from my data application?

Databricks Connect allows you to connect to Databricks from your local machine and run workloads on serverless. See [Databricks Connect](<../23_Developers/databricks_connect_fba110.md>).
