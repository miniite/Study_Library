---
id: "TOOLS/Databricks/MS_Learn/18_Compute/allowlist"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/manage-privileges/allowlist"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Allowlist libraries and init scripts on compute with standard access mode (formerly shared access mode)

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/manage-privileges/allowlist)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn to use the allowlist object to allow init scripts, JAR files, and Maven coordinates on compute with standard access mode.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/manage-privileges/allowlist](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/manage-privileges/allowlist); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In Databricks Runtime 13.3 LTS and above, the `allowlist` in Unity Catalog controls which libraries and init scripts can run on standard access mode compute. This allows users to leverage these artifacts on compute configured with standard access mode.

By default, the allowlist is empty. You cannot disable this feature. To modify the allowlist, you must have the `MANAGE ALLOWLIST` privilege. See [MANAGE ALLOWLIST](<../27_Unity_Catalog/privileges_reference/_index.md>).

You can add a directory or file to the allowlist even if it hasn't been created yet. See [Work with files in Unity Catalog volumes](<../06_Data_guides/volume_files/_index.md>).

Important

Libraries used as JDBC drivers or custom Spark data sources on Unity Catalog-enabled standard compute require `ANY FILE` permissions.

Some installed libraries store data of all users in one common temp directory. These libraries might compromise user isolation.

## Security and operational risks

Understanding the security implications of allowlists is critical for maintaining cluster isolation and protecting your data on standard access mode compute. Proper allowlist usage prevents users from adding arbitrary libraries and init scripts. This reduces the likelihood of security issues, cluster instability, and other unpredictable behavior.

Be deliberate about who receives `MANAGE ALLOWLIST` privileges. Users with `MANAGE ALLOWLIST` privileges can allowlist any path or Maven coordinate, effectively controlling what code can run on standard access mode compute.

As the metastore admin, periodically review items on the allowlist and verify that they come from trusted sources. Allowlisted artifacts can access cluster resources and user data, so they should be subject to the same security and governance controls as other sensitive components.

Databricks recommends these best practices for managing the allowlist:

- Grant the `MANAGE ALLOWLIST` privilege only to metastore admins and trusted platform administrators. For other users, grant `MANAGE ALLOWLIST` only on a temporary, as-needed basis.
- Review and audit allowlist additions regularly.
- Use specific paths and Maven coordinates rather than broad patterns.
- Configure storage locations for allowlisted artifacts with read-only permissions.
- Implement a formal approval process for allowlist additions in production environments.
- Test allowlisted libraries and init scripts in non-production environments before adding them to production allowlists.

## How to add items to the allowlist

You can add items to the `allowlist` with [Catalog Explorer](<../06_Data_guides/catalog_explorer.md>) or the [REST API](https://docs.databricks.com/api/workspace/artifactallowlists).

To open the dialog for adding items to the allowlist in Catalog Explorer, do the following:

1. In your Azure Databricks workspace, click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Click the gear icon ![Gear icon.](<../_media/gearicon_a97e6e_71c917.svg>).
3. Click the metastore name to open the metastore details and permissions UI.
4. Select **Allowed JARs/Init Scripts**.
5. Click **Add**.

Important

This option only displays for users with the `MANAGE ALLOWLIST` privilege on the metastore. If you cannot access the allowlist UI, contact your [metastore admin](<../27_Unity_Catalog/admin_privileges/04_Metastore_admins.md#metastore-admins>) for assistance in allowlisting libraries and init scripts.

## Add an init script to the allowlist

Complete the following steps in the allowlist dialog to add an init script to the allowlist:

1. For **Type**, select **Init Script**.
2. For **Source Type**, select **Volume** or the object storage protocol.
3. Specify the source path to add to the allowlist. See [How are permissions on paths enforced in the allowlist?](#paths).

## Add a JAR to the allowlist

Complete the following steps in the allowlist dialog to add a JAR to the allowlist:

1. For **Type**, select **JAR**.
2. For **Source Type**, select **Volume** or the object storage protocol.
3. Specify the source path to add to the allowlist. See [How are permissions on paths enforced in the allowlist?](#paths).

## Add Maven coordinates to the allowlist

Important

Before adding Maven coordinates to the allowlist, you must have CAN ATTACH TO and CAN MANAGE permissions set on the compute where you want to install the library. See [Compute permissions](<clusters_manage/02_Compute_permissions.md#compute-permissions>).

Complete the following steps in the allowlist dialog to add Maven coordinates to the allowlist:

1. For **Type**, select **Maven**.
2. For **Source Type**, select **Coordinates**.
3. Enter coordinates in the following format: `groudId:artifactId:version`.
   - You can include all versions of a library by allowlisting the following format: `groudId:artifactId`.
   - You can include all artifacts in a group by allowlisting the following format: `groupId`.

## How are permissions on paths enforced in the allowlist?

You can use the allowlist to grant access to JARs or init scripts stored in Unity Catalog volumes and object storage. If you add a path for a directory rather than a file, allowlist permissions propagate to contained files and directories.

Prefix matching is used for all artifacts stored in Unity Catalog volumes or object storage. To prevent prefix matching at a given directory level, include a trailing slash (`/`). For example, `/Volumes/prod-libraries/` will not perform prefix matching for files prefixed with `prod-libraries`. Instead, all files and directories within `/Volumes/prod-libraries/` are added to the allowlist.

You can define permissions at the following levels:

1. The base path for the volume or storage container.
2. A directory nested at any depth from the base path.
3. A single file.

Adding a path to the allowlist only means that the path can be used for either init scripts or JAR installation. Azure Databricks still checks for permissions to access data in the specified location.

The principal used must have `READ VOLUME` permissions on the specified volume. See [READ VOLUME](<../27_Unity_Catalog/privileges_reference/_index.md>).

In dedicated access mode (formerly single user access mode), the identity of the assigned principal (a user or group) is used.

In standard access mode:

- Libraries use the identity of the library installer.
- Init scripts use the identity of the cluster owner.

Note

No-isolation shared access mode does not support volumes, but uses the same identity assignment as standard access mode.

Databricks recommends configuring all object storage privileges related to init scripts and libraries with read-only permissions. Users with write permissions on these locations can potentially modify code in library files or init scripts.

Databricks recommends using Microsoft Entra ID service principals to manage access to JARs or init scripts stored in Azure Data Lake Storage. Use the following linked documentation to complete this setup:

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

Note

Allowlist permissions for JARs and init scripts are managed separately. If you use the same location to store both types of objects, you must add the location to the allowlist for each.
