---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/mounts"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dbfs/mounts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Mounting cloud object storage on Azure Databricks

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dbfs/mounts)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to view, create, and manage tables and databases in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dbfs/mounts](https://learn.microsoft.com/en-us/azure/databricks/dbfs/mounts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

DBFS mounts are a deprecated pattern and are not compatible with Databricks serverless compute architecture. New accounts are provisioned without access to these features. Databricks recommends using Unity Catalog [external locations](<cloud_storage/_index.md>) instead.

Azure Databricks enables users to mount cloud object storage to the Databricks File System (DBFS) to simplify data access patterns for users that are unfamiliar with cloud concepts. Mounted data does not work with Unity Catalog, and Databricks recommends migrating away from using mounts and instead managing data governance with Unity Catalog.

## How does Azure Databricks mount cloud object storage?

Azure Databricks mounts create a link between a workspace and cloud object storage, which enables you to interact with cloud object storage using familiar file paths relative to the Databricks file system. Mounts work by creating a local alias under the `/mnt` directory that stores the following information:

- Location of the cloud object storage.
- Driver specifications to connect to the storage account or container.
- Security credentials required to access the data.

## What is the syntax for mounting storage?

The `source` specifies the URI of the object storage (and can optionally encode security credentials). The `mount_point` specifies the local path in the `/mnt` directory. Some object storage sources support an optional `encryption_type` argument. For some access patterns you can pass additional configuration specifications as a dictionary to `extra_configs`.

Note

Databricks recommends setting mount-specific Spark and Hadoop configuration as options using `extra_configs`. This ensures that configurations are tied to the mount rather than the cluster or session.

```python
dbutils.fs.mount(
  source: str,
  mount_point: str,
  encryption_type: Optional[str] = "",
  extra_configs: Optional[dict[str, str]] = None
)
```

Check with your workspace and cloud administrators before configuring or altering data mounts, as improper configuration can provide unsecured access to all users in your workspace.

Note

In addition to the approaches described in this article, you can automate mounting a bucket with the [Databricks Terraform provider](<../23_Developers/terraform/_index.md>) and [databricks\_mount](https://registry.terraform.io/providers/databricks/databricks/latest/docs/resources/mount).

## Unmount a mount point

To unmount a mount point, use the following command:

```python
dbutils.fs.unmount("/mnt/<mount-name>")
```

Warning

To avoid errors, never modify a mount point while other jobs are reading or writing to it. After modifying a mount, always run `dbutils.fs.refreshMounts()` on all other running clusters to propagate any mount updates. See [refreshMounts command (dbutils.fs.refreshMounts)](<../23_Developers/databricks_utils/_index.md>).

## Mount ADLS or Blob Storage with ABFS

You can mount data in an Azure storage account using a Microsoft Entra ID application service principal for authentication. For more information, see [Connect to Azure Data Lake Storage and Blob Storage](https://learn.microsoft.com/en-us/azure/databricks/connect/storage/azure-storage).

Important

- All users in the Azure Databricks workspace have access to the mounted ADLS account. The service principal you use to access the ADLS account should be granted access only to that ADLS account; it should not be granted access to other Azure resources.
- When you create a mount point through a cluster, cluster users can immediately access the mount point. To use the mount point in another running cluster, you must run `dbutils.fs.refreshMounts()` on that running cluster to make the newly created mount point available for use.
- Unmounting a mount point while jobs are running can lead to errors. Ensure that production jobs do not unmount storage as part of processing.
- Mount points that use secrets are not automatically refreshed. If mounted storage relies on a secret that is rotated, expires, or is deleted, errors can occur, such as `401 Unauthorized`. To resolve such an error, you must unmount and remount the storage.
- Hierarchical namespace (HNS) must be enabled to successfully mount an Azure Data Lake Storage storage account using the ABFS endpoint.

Run the following in your notebook to authenticate and create a mount point.

```python
configs = {"fs.azure.account.auth.type": "OAuth",
          "fs.azure.account.oauth.provider.type": "org.apache.hadoop.fs.azurebfs.oauth2.ClientCredsTokenProvider",
          "fs.azure.account.oauth2.client.id": "<application-id>",
          "fs.azure.account.oauth2.client.secret": dbutils.secrets.get(scope="<scope-name>",key="<service-credential-key-name>"),
          "fs.azure.account.oauth2.client.endpoint": "https://login.microsoftonline.com/<directory-id>/oauth2/token"}

# Optionally, you can add <directory-name> to the source URI of your mount point.
dbutils.fs.mount(
  source = "abfss://<container-name>@<storage-account-name>.dfs.core.windows.net/",
  mount_point = "/mnt/<mount-name>",
  extra_configs = configs)
```

```scala
val configs = Map(
  "fs.azure.account.auth.type" -> "OAuth",
  "fs.azure.account.oauth.provider.type" -> "org.apache.hadoop.fs.azurebfs.oauth2.ClientCredsTokenProvider",
  "fs.azure.account.oauth2.client.id" -> "<application-id>",
  "fs.azure.account.oauth2.client.secret" -> dbutils.secrets.get(scope="<scope-name>",key="<service-credential-key-name>"),
  "fs.azure.account.oauth2.client.endpoint" -> "https://login.microsoftonline.com/<directory-id>/oauth2/token")
// Optionally, you can add <directory-name> to the source URI of your mount point.
dbutils.fs.mount(
  source = "abfss://<container-name>@<storage-account-name>.dfs.core.windows.net/",
  mountPoint = "/mnt/<mount-name>",
  extraConfigs = configs)
```

Replace

- `<application-id>` with the **Application (client) ID** for the Azure Active Directory application.
- `<scope-name>` with the Databricks secret scope name.
- `<service-credential-key-name>` with the name of the key containing the client secret.
- `<directory-id>` with the **Directory (tenant) ID** for the Azure Active Directory application.
- `<container-name>` with the name of a container in the ADLS storage account.
- `<storage-account-name>` with the ADLS storage account name.
- `<mount-name>` with the name of the intended mount point in DBFS.
