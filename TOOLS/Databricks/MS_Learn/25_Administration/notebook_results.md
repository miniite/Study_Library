---
id: "TOOLS/Databricks/MS_Learn/25_Administration/notebook_results"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/notebook-results"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure notebook result storage location

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/notebook-results)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to manage where notebook results get stored for your workspace.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/notebook-results](https://learn.microsoft.com/en-us/azure/databricks/admin/workspace-settings/notebook-results); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Your organization's privacy requirements may require that you store all interactive notebook results in the workspace storage account in your cloud account, rather than the Databricks-managed control plane default location where some notebook command results are stored.

Notebook command output is stored differently depending on how you run the notebook.

By default, when you run a notebook interactively by clicking **Run** in the notebook:

- If the results are small, they are stored in the Azure Databricks [control plane](<../17_Architecture/high_level_architecture.md>), along with the notebook's command contents and metadata.
- Larger results are stored in the workspace storage account in your Azure subscription. Azure Databricks automatically creates the workspace storage account. Azure Databricks uses this storage area for workspace system data and your workspace's [DBFS root](<../06_Data_guides/dbfs_root.md>). Notebook results are stored in workspace system data storage, which is not accessible by users. See [Workspace storage](<../17_Architecture/high_level_architecture.md#storage>).

When you run a notebook as a job, by scheduling it or by clicking **Run now** on the Jobs page, all results are stored in the workspace storage account in your account.

You can configure your workspace to [store all interactive notebook results in your cloud account](#configure-the-storage-location-for-all-interactive-notebook-results), regardless of result size.

## Configure the storage location for interactive notebook results

You can configure your workspace to store all interactive notebook results in your Azure subscription, rather than the control plane. You can enable this feature using the [admin settings page](#interactive-results-in-customer-account-admin-console) or [REST API](#interactive-results-in-customer-account-api). This configuration has no effect on notebooks run as jobs, whose results are already stored in your Azure subscription by default.

Keep the following points in mind:

- Changes to this configuration are effective only for new results. Existing notebook results are not moved.
- Some metadata about the results, such as chart column names, continue to be stored in the control plane.
- Increased storage costs may be incurred on your cloud provider.
- Increased network and IO latency may occur when reading and writing results.

## Store all notebook results in your account using the admin settings page

As a workspace administrator:

1. Go to the [settings page](<admin_concepts/_index.md>).
2. Click the **Security** tab.
3. Click the **Store interactive notebook results in customer account** toggle.

### Store all notebook results in your account using the REST API

To configure your workspace to store all notebook results in your Azure subscription using the REST API:

- You must be a workspace administrator.
- You need a [personal access token](https://docs.databricks.com/api/workspace/tokenmanagement). The instructions that follow assume that you have configured a `.netrc` file with your personal access token so that you can use the `-n` option in `curl` commands. See the article referenced above for details.

To get the current setting, call the `GET /workspace-conf` endpoint and set `keys` to `storeInteractiveNotebookResultsInCustomerAccount`:

```bash
curl -n --request GET \
  'https://<databricks-instance>/api/2.0/workspace-conf?keys=storeInteractiveNotebookResultsInCustomerAccount'
```

To enable your workspace to store interactive notebook results in your Azure subscription, call the `PATCH /workspace-conf` endpoint and set `storeInteractiveNotebookResultsInCustomerAccount` to `true` in the request body:

```bash
curl -n --request PATCH \
 'https://<databricks-instance>/api/2.0/workspace-conf' \
 --header 'Content-Type: text/plain' \
 --data-raw '{
    "storeInteractiveNotebookResultsInCustomerAccount": "true"
}'
```

To disable the feature, set the same flag to `false`:

```bash
curl -n --request PATCH \
  'https://<databricks-instance>/api/2.0/workspace-conf' \
 --header 'Content-Type: text/plain' \
 --data-raw '{
    "storeInteractiveNotebookResultsInCustomerAccount": "false"
}'
```
