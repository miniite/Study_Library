---
id: "TOOLS/Databricks/MS_Learn/25_Administration/serverless_workspaces"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/workspace/serverless-workspaces"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a serverless workspace

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/workspace/serverless-workspaces)

<!-- explainer:start -->
> **From Microsoft Learn** - Serverless Azure Databricks workspaces come preconfigured with serverless compute and default storage, a managed SaaS experience. See benefits and limitations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/workspace/serverless-workspaces](https://learn.microsoft.com/en-us/azure/databricks/admin/workspace/serverless-workspaces); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A serverless workspace is a workspace deployed in your Azure Databricks account that comes preconfigured with serverless compute and default storage, providing a fully managed, enterprise-ready SaaS experience.

Serverless workspaces are ideal for many use cases. They can be a production-level environment for organizations that exclusively use serverless compute, or a composable, short-lived environment for internal training and testing. Additionally, account admins without permission to provision traditional cloud infrastructure can still deploy and manage serverless workspaces.

For guidance on how to use serverless workspaces, see [Best practices for serverless workspaces](<serverless_workspaces_best_practices.md>).

## Requirements

- The serverless workspace must be deployed in a region that supports serverless compute. See [Serverless availability](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#serverless-azure).

## Compute in serverless workspaces

All workloads in serverless workspaces are powered by serverless compute. Serverless compute uses [environment versions](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/) instead of traditional Databricks Runtime versions. This allows Azure Databricks to deliver performance improvements, security enhancements, and bug fixes without requiring any code changes to workloads.

For information about the types of serverless compute available on Azure Databricks, see [Connect to serverless compute](<../18_Compute/serverless.md>).

## Storage in serverless workspaces

Serverless workspaces come with default storage. Default storage provides a fully managed storage location you can use in your workspace. For more information about default storage, see [Default storage in Databricks](<default_storage.md>).

For information on monitoring default storage costs in your account, see [Monitor default storage costs](<default_storage_ed0254.md>).

### Using data in your cloud storage

You can also create a connection between a cloud storage account and your serverless workspace. Among other things, this allows you to ingest raw data into your workspace, create and read managed tables in secure cloud storage, create external tables, and read and write unstructured data.

For instructions, see [Connect to cloud object storage using Unity Catalog](<../06_Data_guides/cloud_storage/_index.md>).

## Create a serverless workspace

You can create a serverless workspace from your Azure portal:

1. In the Azure portal, search for and select **Azure Databricks**.
2. Click **+Create** to create a new workspace.
3. Select a resource group or create a new one.
4. Enter a workspace name.
5. Select the desired region.
6. For **Workspace type**, select **Serverless** to create a new serverless workspace.
7. If you would like to set up customer-managed keys, click **Next: Encryption** and set up a key for managed services.
8. Click **Review + create**.
9. Click **Create**.

### Configure customer-managed keys

For serverless workspaces, you only need to configure customer-managed keys for managed services. The key for DBFS root is not applicable because storage in serverless workspaces is a managed service. The key for managed services encrypts data in the workspace catalogs and the workspace root storage.

Additionally, keys for Azure managed disks do not apply because serverless workspaces only support serverless compute. Disks for serverless compute resources are short-lived and tied to the lifecycle of the serverless workload.

For instructions, see [Enable customer-managed keys for managed services](<../26_Security_compliance/customer_managed_key_managed_services_azure/_index.md>).

## Serverless workspace limitations

Serverless workspaces are limited by both serverless compute limitations and default storage limitations:

- For a list of serverless compute limitations, see [Serverless compute limitations](<../18_Compute/limitations/_index.md>).
- For a list of default storage limitations, see [Limitations](<default_storage.md#limitations>).
