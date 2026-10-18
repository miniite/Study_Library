---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/dbt_platform"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/dbt-platform"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# dbt platform task for jobs

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/dbt-platform)

<!-- explainer:start -->
> **From Microsoft Learn** - Configure a dbt platform task in a Lakeflow Job to orchestrate, trigger, and monitor existing dbt platform jobs from Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/dbt-platform](https://learn.microsoft.com/en-us/azure/databricks/jobs/tasks/dbt-platform); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Use the dbt platform task to orchestrate and monitor existing dbt platform jobs directly from Azure Databricks. Select and trigger dbt jobs, set auto-retry options for failures, and monitor runs.

## Differences between dbt platform and dbt tasks

Jobs offers two task types for dbt projects. Choose the right one based on where your dbt project is managed:

**dbt platform task**: Use this to orchestrate pre-existing dbt platform jobs. It connects to the dbt platform API and triggers a run there. Choose this if you want to centralize orchestration in Azure Databricks while retaining all dbt platform benefits, such as monitoring and scheduling.

**dbt task**: Use this to run dbt core projects on a Azure Databricks cluster with code from Git. Choose this if you need full control over the execution environment and prefer to manage dependencies entirely within Azure Databricks. See [dbt task for jobs](<dbt.md>).

## Requirements

To use the dbt platform task, you must meet the following prerequisites:

- A workspace admin must enable the preview. See [Manage Azure Databricks previews](<../25_Administration/manage_previews.md>).
- You must have `CREATE CONNECTION` privileges on the Unity Catalog metastore in your workspace.
- Access to an existing dbt project with a defined job in the dbt platform. To learn more, see [Jobs in the dbt platform](https://docs.getdbt.com/docs/deploy/jobs) in the dbt documentation.
- Permissions to generate a service token in the dbt platform. To learn more, see [Service account tokens](https://docs.getdbt.com/docs/dbt-cloud-apis/service-tokens).

Note

For security and operational stability, Databricks recommends generating a service account token, not a personal access token. Service account tokens aren't tied to an individual user and can be easily scoped to provide the minimum necessary permissions.

## Gather dbt platform details

To integrate dbt with Azure Databricks, you need the following three details:

- Your dbt platform Account ID.
- An API key generated in the dbt platform.
- Your dbt platform deployment host URL.

The following sections describe how to find this required information.

### Get your account ID

To retrieve your account ID:

1. Log in to the dbt platform.
2. Navigate to **Settings** > **Account Settings**.
3. Get the Account ID from the URL suffix, which is in the following format: `https://cloud.getdbt.com/settings/accounts/{account_id}`.

### Get your API key

To retrieve your API key:

1. Log in to the dbt platform.
2. Navigate to **Settings** > **Profile Setting** > **Your Profile** > **Access API** > **API Key**.

### Host URL

Your host URL depends on your location and tenancy. See [Access, Regions, & IP addresses](https://docs.getdbt.com/docs/cloud/about-cloud/access-regions-ip-addresses) in the dbt documentation to find the URL for your region.

Identify your region and tenancy (Multi-tenant or Cell-based). Use the **Access URL** column to get your host URL.

| Tenancy Type | Region Example | Host URL Example |
| --- | --- | --- |
| Multi-tenant | North America | `https://cloud.getdbt.com` |
| Cell-based | North America (`us-east-1`) | `https://12345.us1.dbt.com` (using `12345` as the Account ID) |

## dbt platform connection setup

Use the following steps to set up your dbt platform connection in Azure Databricks.

1. Click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog** in the sidebar.
2. Click ![Plus icon.](<../_media/plusicon_83f045_936c65.svg>) the plus icon in the schema browser. Then, click **Create a connection**. The **Set up connection** form opens.
3. Enter the following information, then click **Next**:
   - In **Connection name**, enter a name.
   - For **Connection type**, choose **dbt platform**.
4. Enter your dbt platform host URL in the **Host** text field. Do not include a trailing slash (`/`).
5. Enter your dbt platform Account ID and the API Token you collected in a previous step.
6. Click **Create connection** to confirm the connection details.
7. (Optional) Grant other users privileges to use the connection:
   - Choose the user IDs and groups you want to grant privileges to in the **Principals** drop-down menu.
   - Select the privileges you want to grant.
   - Click **Confirm**.

For more about viewing, editing, or deleting Unity Catalog connections, see [Unity Catalog connections](<../06_Data_guides/uc_connections.md>).

## Create a new job with a dbt platform task

1. In your workspace, click ![Workflows icon.](<../_media/workflowsicon_678b2d_cc3b6a.svg>) **Jobs & Pipelines** in the sidebar.
2. Click **Create**, then **Job**. The new job is automatically named with an associated timestamp.
3. (Optional) Click the job name and enter a new name to edit it.
4. Click **Add another task type**. Search for dbt platform and click the tile to select it.
5. Enter a **Task name**.
6. Use the **dbt platform connection** drop-down menu to select the connection created previously.
7. Use the **dbt platform job** drop-down menu to select the dbt platform job that you want to orchestrate.
8. (Optional) To configure retries, run-duration or streaming-backlog thresholds, or notifications, see  [Advanced task settings](<configure_task/_index.md>).
9. Click **Save task**.
10. (Optional) Click **Run now** to manually test your job.

To edit, clone, disable, or delete this task, see [Configure and edit tasks in Lakeflow Jobs](<configure_task/_index.md>).

## Set a schedule or trigger

You can configure jobs to automatically trigger according to a time-based schedule or the arrival of new data. To learn more about the available options, see [Automate jobs with schedules and triggers](<triggers.md>).

Note

Continuous triggers are not supported for dbt platform jobs.

## Monitor runs

You can monitor Lakeflow jobs in the Azure Databricks UI. For dbt platform jobs, you can also open a link that points to job run details in the dbt platform.

To monitor a run:

1. Click **Jobs & Pipelines** in the workspace sidebar.
2. (Optional) Select the **Jobs** and **Owned by me** filters.
3. Click your job's **Name** link.

   The **Runs** tab appears, showing matrix and list views of active and completed runs.
4. Click the link for the run in the **Start time** column in the runs list view. The dbt platform job status opens.
5. Click **View in dbt** to see the job run details in the dbt platform.
