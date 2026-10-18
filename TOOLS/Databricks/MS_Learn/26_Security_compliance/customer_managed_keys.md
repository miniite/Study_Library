---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/customer_managed_keys"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/keys/customer-managed-keys"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Customer-managed keys for encryption

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/keys/customer-managed-keys)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about using your own key with a Databricks workspace to encrypt some types of data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/keys/customer-managed-keys](https://learn.microsoft.com/en-us/azure/databricks/security/keys/customer-managed-keys); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This feature requires the [Premium plan](https://databricks.com/product/pricing/platform-addons).

This page provides an overview of customer-managed keys for encryption. Some services and data support adding a customer-managed key to help protect and control access to encrypted data. You can use the key management service in your cloud to maintain a customer-managed encryption key.

Azure Databricks supports customer-managed keys from Azure Key Vault vaults and Azure Key Vault Managed HSM (Hardware Security Modules).

## Customer-managed key use cases

Azure Databricks has three customer-managed key features for different types of data:

- [Customer-managed keys for Azure managed disks](<cmk_managed_disks_azure.md>)
- [Customer-managed keys for managed services](<cmk_managed_services_azure.md>)
- [Customer-managed keys for DBFS root](<customer_managed_keys_dbfs.md>)

The following table lists which customer-managed key features are used for which types of data.

| Type of data | Location | Customer-managed key feature |
| --- | --- | --- |
| AI/BI dashboards | Control plane | [Managed services](<cmk_managed_services_azure.md>) |
| Genie Agents | Control plane | [Managed services](<cmk_managed_services_azure.md>) |
| Notebook source and metadata | Control plane | [Managed services](<cmk_managed_services_azure.md>) |
| Personal access tokens (PAT) or other credentials used for [Git integration with Databricks Git folders](<../23_Developers/repos_setup/_index.md>) | Control plane | [Managed services](<cmk_managed_services_azure.md>) |
| Secrets stored by the [secret manager APIs](<secrets/_index.md>) | Control plane | [Managed services](<cmk_managed_services_azure.md>) |
| Databricks SQL queries and query history | Control plane | [Managed services](<cmk_managed_services_azure.md>) |
| [AI Search](<../13_Develop_agents/ai_search/_index.md>) indexes and metadata | Serverless compute plane | [Managed services](<cmk_managed_services_azure.md>) |
| [Lakebase Autoscaling](<../08_Lakebase_Postgres/customer_managed_keys.md>) project data | Control plane | [Managed services](<cmk_managed_services_azure.md>) |
| [Customer-accessible DBFS root data](<../06_Data_guides/dbfs_root.md>) | Your workspace's [DBFS root](<../06_Data_guides/dbfs_root.md>) in your workspace storage account in your Azure subscription. This also includes the FileStore area. | [DBFS root](<customer_managed_keys_dbfs.md>) |
| [Job](<../07_Data_Engineering/jobs.md>) results | Workspace storage account in your Azure subscription | [DBFS root](<customer_managed_keys_dbfs.md>) |
| [Databricks SQL](<../09_Data_warehousing/sql.md>) results | Workspace storage account in your Azure subscription | [DBFS root](<customer_managed_keys_dbfs.md>) |
| [MLflow Models](<../15_Machine_learning/models/_index.md>) | Workspace storage account in your Azure subscription | [DBFS root](<customer_managed_keys_dbfs.md>) |
| [Lakeflow pipelines](<../07_Data_Engineering/ldp.md>) | If you use a DBFS path in your DBFS root, this is stored in your workspace storage account in your Azure subscription. This does not apply to [DBFS paths that represent mount points](<../06_Data_guides/mounts.md>) to other data sources. | [DBFS root](<customer_managed_keys_dbfs.md>) |
| [Interactive notebook results](<../25_Administration/notebook_results.md>) | By default, when you run a notebook interactively (rather than as a job) results are stored in the control plane for performance with some large results stored in your workspace storage account in your Azure subscription. You can choose to configure Azure Databricks to store all interactive notebook results in your workspace storage account. See [Configure the storage location for interactive notebook results](<../25_Administration/notebook_results.md#configure-the-storage-location-for-all-interactive-notebook-results>). | For partial results in the control plane, use a customer-managed key for [managed services](<cmk_managed_services_azure.md>). For results in the workspace storage account, which you can configure for all result storage, use a customer-managed key for [DBFS root](<cmk_managed_services_azure.md>). |
| Other workspace system data in the workspace storage account that is inaccessible through DBFS, such as notebook revisions. | Workspace storage account in your Azure subscription | [DBFS root](<customer_managed_keys_dbfs.md>) |
| [Managed disks](https://learn.microsoft.com/en-us/azure/virtual-machines/managed-disks-overview) | Temporary disk storage of VMs in compute resources such as clusters. Applies only to compute resources in the classic compute plane in your Azure subscription. See [Serverless compute and customer-managed keys](#serverless). | [Managed disks](<cmk_managed_disks_azure.md>) |
| [Model Serving container images and model artifacts](<../15_Machine_learning/manage_serving_endpoints/_index.md>) | Control plane | Managed services |

For additional security for your workspace storage account instance in your Azure subscription, you can enable double encryption and firewall support. See [Configure double encryption for DBFS root](<double_encryption.md>) and [Enable firewall support for your workspace storage account](<firewall_support/_index.md>).

Important

Only AI/BI dashboards created after November 1, 2024, are encrypted and compatible with customer-managed keys.

Only Genie Agents created after April 10, 2025, are encrypted and compatible with customer-managed keys.

## Serverless compute and customer-managed keys

[Databricks SQL Serverless](<../18_Compute/sql_warehouse.md>) supports:

- [Customer-managed keys for managed services](<cmk_managed_services_azure.md>) for Databricks SQL queries and query history.
- [Customer-managed keys for DBFS root storage](<customer_managed_keys_dbfs.md>) for Databricks SQL results.

  [Customer-managed keys for managed disk storage](<cmk_managed_disks_azure.md>) do not apply to serverless compute resources. Disks for serverless compute resources are short-lived and tied to the lifecycle of the serverless workload. When compute resources are stopped or scaled down, the VMs and their storage are destroyed.

### Model Serving

Resources for [Model Serving](<../15_Machine_learning/model_serving/_index.md>), a serverless compute feature, are generally in two categories:

- **Resources you create**: Model artifacts and version metadata are stored in your workspace's root storage. Both Model Serving and MLflow use this storage. You can configure customer-managed key encryption for this data.
- **Resources Azure Databricks creates**: Container images and model artifacts are stored in the Databricks managed registry. Customer-managed keys for managed services encrypt this data.
