---
id: "TOOLS/Databricks/MS_Learn/05_Workspace_UI/workspace_details"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/05_Workspace_UI"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/workspace/workspace-details"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Get identifiers for workspace objects

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/workspace/workspace-details)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to get your workspace instance name and ID, cluster URLs, notebook URLs, model IDs, and job URLs in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/workspace/workspace-details](https://learn.microsoft.com/en-us/azure/databricks/workspace/workspace-details); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article explains how to get workspace, classic compute, dashboard, directory, model, notebook, and job identifiers and URLs in Azure Databricks.

## Workspace instance names, URLs, and IDs

A unique *instance name*, also known as a *per-workspace URL*, is assigned to each Azure Databricks deployment. It is the fully-qualified domain name used to log into your Azure Databricks deployment and make API requests.

An Azure Databricks *[workspace](<workspace.md>)* is where the Azure Databricks platform runs and where you can create Spark clusters and schedule workloads. A workspace has a unique numerical workspace ID.

### Per-workspace URL

The unique per-workspace URL has the format `adb-<workspace-id>.<random-number>.azuredatabricks.net`. The workspace ID appears immediately after `adb-` and before the “dot” (.). For the per-workspace URL `https://adb-5555555555555555.19.azuredatabricks.net/`:

- The *workspace URL* is `https://adb-5555555555555555.19.azuredatabricks.net/`
- The *instance name* is `adb-5555555555555555.19.azuredatabricks.net`.
- The *workspace ID* is `5555555555555555`.

#### Determine per-workspace URL

You can determine the per-workspace URL for your workspace:

- In your browser when you are logged in:

  ![Workspace](<../_media/workspace_azure_471ef8_4a39d7.png>)
- In the Azure portal, by selecting the resource and noting the value in the **URL** field:

  ![Workspace URL](<../_media/azure_workspace_url_6dbcf6_df5812.png>)
- Using the Azure API. See [Get a per-workspace URL using the Azure API](<per_workspace_urls.md#get-a-per-workspace-url-using-the-azure-api>).

### Legacy regional URL

Important

Avoid legacy regional URLs. They:

- May not work with new workspaces.
- Are less reliable and slower than per-workspace URLs.
- Can break features that require workspace IDs.

The legacy regional URL is composed of the region where the Azure Databricks workspace is deployed plus the domain `azuredatabricks.net`, for example, `https://westus.azuredatabricks.net/`.

- If you log in to a legacy regional URL like `https://westus.azuredatabricks.net/`, the instance name is `westus.azuredatabricks.net`.
- The workspace ID appears in the URL only after you have logged in using a legacy regional URL. It appears after the `o=`. In the URL `https://<databricks-instance>/?o=6280049833385130`, the workspace ID is `6280049833385130`.

## Compute resource URL and ID

Azure Databricks [compute resources](<../18_Compute/compute.md>) provide a unified platform for various use cases such as running production ETL pipelines, streaming analytics, ad-hoc analytics, and machine learning. Each classic compute resource has a unique ID called the cluster ID. This applies to both all-purpose and job clusters, but not serverless compute. You need the cluster ID to get the details of a cluster using the REST API.

To get the cluster ID, click ![compute icon](<../_media/compute_icon_ab0f0a_621374.png>) **Compute** on the sidebar and then select a cluster name. The cluster ID is the number after the `/clusters/` component in the URL of this page.

```
https://<databricks-instance>/compute/clusters/<cluster-id>
```

In the following screenshot, the cluster ID is `0130-201722-abcdefgh`.

![Cluster URL](<../_media/azure_compute_6adc98_2d4e15.png>)

## Dashboard URL and ID

An AI/BI [dashboard](<../16_Business_intelligence/dashboards.md>) is a presentation of data visualizations and commentary. Each dashboard has a unique ID. You can use this ID to construct direct links that include preset filter and parameter values, or access the dashboard using the REST API.

- Example dashboard URL:

  ```
  https://adb-62800498333851.30.azuredatabricks.net/sql/dashboardsv3/01ef9214fcc7112984a50575bf2b460f
  ```

- Example dashboard ID: `01ef9214fcc7112984a50575bf2b460f`

## Notebook URL and ID

A *[notebook](<../20_Notebooks/notebooks.md>)* is a web-based interface to a document that contains runnable code, visualizations, and narrative text. Notebooks are one interface for interacting with Azure Databricks. Each notebook has a unique ID. The notebook URL has the notebook ID, hence the notebook URL is unique to a notebook. It can be shared with anyone on Azure Databricks platform with permission to view and edit the notebook. In addition, each notebook command (cell) has a different URL.

To find a notebook URL or ID, open a notebook. To find a cell URL, click the contents of the command.

- Example notebook URL:

  ```
  https://adb-62800498333851.30.azuredatabricks.net/?o=6280049833385130#notebook/1940481404050342`
  ```
- Example notebook ID: `1940481404050342`.
- Example command (cell) URL:

  ```
  https://adb-62800498333851.30.azuredatabricks.net/?o=6280049833385130#notebook/1940481404050342/command/2432220274659491
  ```

## Folder ID

A *[folder](<workspace_browser.md#folders>)* is a directory used to store files that can used in the Azure Databricks workspace. These files can be notebooks, libraries or subfolders. There is a specific id associated with each folder and each individual sub-folder. The Permissions API refers to this id as a directory\_id and is used in setting and updating permissions for a folder.

To retrieve the directory\_id , use the Workspace API:

```bash
curl -n -X GET -H 'Content-Type: application/json' -d '{"path": "/Users/me@example.com/MyFolder"}' \
https://<databricks-instance>/api/2.0/workspace/get-status
```

This is an example of the API call response:

```json
{
  "object_type": "DIRECTORY",
  "path": "/Users/me@example.com/MyFolder",
  "object_id": 123456789012345
}
```

## Model ID

A model refers to an [MLflow registered model](<../15_Machine_learning/manage_model_lifecycle/_index.md>), which lets you manage MLflow Models in production through stage transitions and versioning. The registered model ID is required for changing the permissions on the model programmatically through the [Permissions API](https://docs.databricks.com/api/workspace/permissions).

To get the ID of a registered model, you can use the [Workspace API](https://docs.databricks.com/api/workspace/introduction) endpoint `mlflow/databricks/registered-models/get`. For example, the following code returns the registered model object with its properties, including its ID:

```bash
curl -n -X GET -H 'Content-Type: application/json' -d '{"name": "model_name"}' \
https://<databricks-instance>/api/2.0/mlflow/databricks/registered-models/get
```

The returned value has the format:

```json
{
  "registered_model_databricks": {
    "name": "model_name",
    "id": "ceb0477eba94418e973f170e626f4471"
  }
}
```

## Job URL and ID

A *[job](<../07_Data_Engineering/jobs.md>)* is a way of running a notebook or JAR either immediately or on a scheduled basis.

To get a job URL, click ![Jobs Icon](<../_media/jobs_icon_459f1f_e61cc7.png>) **Jobs & Pipelines** on the sidebar and click a job name. The job ID appears after `/jobs/` in the URL. Use the job URL to navigate to a job and its run history. To link directly to a specific run, for example to share in a support ticket, use the run URL instead. See [Job run URL and ID](#job-run-url).

In the following screenshot, the job URL is:

```
https://adb-westus.18.azuredatabricks.net/jobs/5?o=1248852073749208
```

In this example, the job ID is `5`.

![Job URL](<../_media/azure_jobs_28d216_3780e3.png>)

## Job run URL and ID

A single [job](<../07_Data_Engineering/jobs.md>) can have many runs. Each run has its own unique *run ID* and its own URL, which are distinct from the job ID and job URL. When you share a link to a specific run, for example, in a support ticket, use the run URL rather than the job URL so the recipient opens the correct run.

The run URL has the format:

```
https://<databricks-instance>/jobs/<job-id>/runs/<run-id>
```

To find the run ID or URL in the workspace UI:

- On the **Runs** tab for a job, click the link in the **Start time** column to open the **Job run details** page. The run ID appears in the browser address bar after `/runs/`. Copy the address to share the run.
- On the **Job run details** page, the URL in the address bar contains both the job ID and the run ID in the form `/jobs/<job-id>/runs/<run-id>`.

To get the run ID or URL programmatically:

- **Jobs API**: Call the [Get a single job run](https://docs.databricks.com/api/workspace/jobs/getrun) endpoint. The response includes `run_id` and `run_page_url`, which is the direct UI link to the run.
- **System tables**: The `system.lakeflow.job_run_timeline` table includes both `job_id` and `run_id` columns. See [Jobs system table reference](<../25_Administration/jobs/_index.md>).

Note

For runs triggered by another job, for example a task that uses the [**Run Job**](<../07_Data_Engineering/run_job.md>) task type, the `parent_run_id` field identifies the parent run. See [Add notifications on a job](<../07_Data_Engineering/notifications.md>).
