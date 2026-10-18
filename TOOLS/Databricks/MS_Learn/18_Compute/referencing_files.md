---
id: "TOOLS/Databricks/MS_Learn/18_Compute/referencing_files"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/init-scripts/referencing-files"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# What files can I reference in an init script?

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/init-scripts/referencing-files)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about support for referencing other files in init scripts stored in different locations on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/init-scripts/referencing-files](https://learn.microsoft.com/en-us/azure/databricks/init-scripts/referencing-files); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The support for referencing other files in an init script depends on where the referenced files are stored. This article outlines this behavior and provides recommendations.

Databricks recommends managing all init scripts as cluster-scoped init scripts.

## What identity is used to run init scripts?

In dedicated access mode (formerly single user), the identity of the assigned principal (the user or group) is used.

In standard access mode (formerly shared) or no-isolation shared access mode, init scripts use the identity of the cluster owner.

Not all locations for storing init scripts are supported on all Databricks Runtime versions and access modes. See [Where can init scripts be installed?](<init_scripts.md#compatibility>).

## Can I reference files in Unity Catalog volumes from init scripts?

You can reference libraries and init scripts stored in Unity Catalog volumes from init scripts stored in Unity Catalog volumes.

Important

Credentials required to access other files stored in Unity Catalog volumes are only made available within init scripts stored in Unity Catalog volumes. You cannot reference any files in Unity Catalog volumes from init scripts configured from other locations.

For clusters with standard access mode, only the configured init script needs to be added to the allowlist. Access to other files referenced in the init script is governed by Unity Catalog.

## Can I reference workspace files from init scripts?

In Databricks Runtime 11.3 LTS and above, you can reference other workspace files such as libraries, configuration files, or shell scripts from init scripts stored with workspace files.

## Can I reference files in cloud object storage from init scripts?

You can reference libraries and init scripts stored in cloud object storage from init scripts.

For clusters with standard access mode, only the configured init script needs to be added to the allowlist. Access to other files referenced in the init script is determined by access configured to cloud object storage.

Databricks recommends using Microsoft Entra ID service principals to manage access to libraries and init scripts stored in Azure Data Lake Storage. Use the following linked documentation to complete this setup:

1. Create a service principal with read and list permissions on your desired blobs. See [Connect to Azure Data Lake Storage and Blob Storage](https://learn.microsoft.com/en-us/azure/databricks/connect/storage/azure-storage).
2. Save your credentials using secrets. See [Manage secrets](<../26_Security_compliance/secrets/_index.md>).
3. Set the properties in the Spark configuration and environmental variables while creating a cluster, as in the following example:

   Spark config:

   ```ini
   spark.hadoop.fs.azure.account.auth.type.<storage-account>.dfs.core.windows.net OAuth
   spark.hadoop.fs.azure.account.oauth.provider.type.<storage-account>.dfs.core.windows.net org.apache.hadoop.fs.azurebfs.oauth2.ClientCredsTokenProvider
   spark.hadoop.fs.azure.account.oauth2.client.id.<storage-account>.dfs.core.windows.net <application-id>
   spark.hadoop.fs.azure.account.oauth2.client.secret.<storage-account>.dfs.core.windows.net {{secrets/<secret-scope>/<service-credential-key>}}
   spark.hadoop.fs.azure.account.oauth2.client.endpoint.<storage-account>.dfs.core.windows.net https://login.microsoftonline.com/<tenant-id>/oauth2/token
   ```

   Environmental variables:

   ```ini
   SERVICE_CREDENTIAL={{secrets/<secret-scope>/<service-credential-key>}}
   ```
4. (Optional) Refactor init scripts using [azcopy](https://learn.microsoft.com/en-us/azure/storage/common/storage-ref-azcopy) or the [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/).

   You can reference environmental variables set during cluster configuration within your init scripts to pass credentials stored as secrets for validation.
