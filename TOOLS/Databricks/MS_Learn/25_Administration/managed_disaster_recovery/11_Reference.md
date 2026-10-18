---
id: "TOOLS/Databricks/MS_Learn/25_Administration/managed_disaster_recovery/11_Reference"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/managed-disaster-recovery"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Managed disaster recovery - Reference

[← Limitations](<10_Limitations.md>) · [overview ↑](<_index.md>) · section 11/11 of [Managed disaster recovery](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/11)** - Use managed disaster recovery to replicate your Azure Databricks deployment across regions and fail over from the account console.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/managed-disaster-recovery](https://learn.microsoft.com/en-us/azure/databricks/admin/managed-disaster-recovery); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When a resource cannot be replicated, the failover group surfaces an error class in the `system.replication.states` system table, along with a message identifying the affected resource. The following sections cover the most common error classes and how to resolve them. Replication recovers automatically after you correct the underlying problem.

`DR_MISSING_DEPENDENCY`

An asset references a dependency that does not exist in the secondary, so the asset cannot be replicated. The subclass identifies the missing dependency type and appears as `DR_MISSING_DEPENDENCY.CATALOG`, `.SCHEMA`, `.TABLE`, or `.RESOURCE`. The resolution is the same for all of them.

1. Check whether the asset is also broken in the primary because of the missing dependency. If it is, fix or remove the asset in the primary.
2. If the asset is valid in the primary, the dependency is either not in the replication scope of any failover group, or it is in scope of this or another failover group but failed to replicate. If the dependency is not in scope, edit the failover group's [replication scope](#set-up) to also replicate it. If the dependency is already in scope, check `system.replication.states` for the error blocking its replication and resolve that error.

`DR_INVALID_CONFIGURATION.MISSING_LOCATION_MAPPING`

Managed DR decides where to place each replicated asset by applying the failover group's storage mappings to the asset's source storage location. A mapping matches a location exactly, or as a prefix that also covers child paths. This error means no mapping covers a source storage location, so managed DR cannot determine where in the secondary to place the asset. For external tables and volumes, a missing mapping means the same location URI is used on the primary and secondary. The `storage_location` in the message is the unmapped **source** path.

1. In the account console, go to **Resilience** → **Failover groups** and edit the failover group.
2. Under **Storage mappings**, add or widen a mapping so it covers the source location in the message. To cover child paths, map a parent path and add the `/*` suffix for prefix matching. See [storage mappings](#set-up).
3. Confirm an external location in the secondary metastore already covers the mapping's target path. The failover group rejects a mapping whose target is not under an existing external location, so create that external location first if it does not exist. See [Connect to cloud object storage using Unity Catalog](<../../06_Data_guides/cloud_storage/_index.md>).

`DR_INVALID_CONFIGURATION.MISSING_EXTERNAL_LOCATION`

A storage mapping resolved a replicated asset to a target path in the secondary, but no external location in the secondary metastore covers that path, so Unity Catalog has nowhere to place the asset's data. The `storage_location` in the message is the uncovered **secondary (target)** path.

This usually means one of two things: an external location that previously covered the path was removed or narrowed, or a newly replicated asset resolves to a secondary path that no external location covers. The second case happens, for example, when you create an external table in the primary under a storage path that none of your storage mappings cover. Managed DR then falls back to the table's original path, which no external location in the secondary metastore covers, so the data has nowhere to land.

1. Identify the uncovered secondary path from the message's `storage_location`.
2. Decide which external location in the secondary metastore should cover that path: an existing external location that you extend, or a new one that you create.
3. Either adjust the failover group's [storage mappings](#set-up) so the path resolves under an external location that already exists, or create the external location (with its storage credential) and extend the mapping to point to it. See [Connect to cloud object storage using Unity Catalog](<../../06_Data_guides/cloud_storage/_index.md>).

`DR_INTERNAL_ERROR`

A system-side fault occurred during replication. No action is required; the system recovers automatically. Contact Azure Databricks support if the problem does not resolve on its own.

`DR_INVALID_CONFIGURATION.CROSS_CATALOG_VIEW_PERMISSION`

Managed DR replicates the view along with its grants, but a view that references objects in other catalogs also needs its owner to have access to those referenced objects in the secondary, because the view runs with the owner's privileges. This error means the owner is missing that access on the secondary, so you must grant it on the referenced objects there.

1. Find the objects the view references and the view's owner. Referenced objects appear as fully qualified `catalog.schema.object` names in the definition; grants must go to the owner, which you can also read from the **Owner** field in Catalog Explorer.

   ```sql
   SHOW CREATE TABLE <catalog>.<schema>.<view>;
   ```
2. On the secondary, check the owner's current privileges on each referenced object. Reading a table requires `USE CATALOG` on its catalog, `USE SCHEMA` on its schema, and `SELECT` on the table.

   ```sql
   SHOW GRANTS `<view_owner>` ON CATALOG <ref_catalog>;
   SHOW GRANTS `<view_owner>` ON SCHEMA <ref_catalog>.<ref_schema>;
   SHOW GRANTS `<view_owner>` ON TABLE <ref_catalog>.<ref_schema>.<ref_table>;
   ```
3. Grant the view owner any missing privileges on each referenced object.

   ```sql
   GRANT USE CATALOG ON CATALOG <ref_catalog> TO `<view_owner>`;
   GRANT USE SCHEMA ON SCHEMA <ref_catalog>.<ref_schema> TO `<view_owner>`;
   GRANT SELECT ON TABLE <ref_catalog>.<ref_schema>.<ref_table> TO `<view_owner>`;
   ```
4. Confirm that every catalog the view references is included in a failover group's [replication scope](#set-up), so it also exists in the secondary.

For more information, see [Manage privileges in Unity Catalog](<../../27_Unity_Catalog/manage_privileges/_index.md>).

`DR_INVALID_CONFIGURATION.NETWORK_UNAUTHORIZED_ACCESS`

During cross-region table-data replication, the secondary workspace's serverless compute reads data from the source storage, and the storage denied the network connection: a storage firewall or network rule blocked it, or a required private endpoint is missing or unapproved.

Verify that your source and secondary storage allow Azure Databricks serverless network access, as described in [Requirements](#requirements).

`DR_INVALID_CONFIGURATION.SERVERLESS_COMPUTE_PERMISSION`

Managed DR uses serverless compute in the secondary workspace to copy data, and serverless compute is not permitted there. This usually means serverless is turned off for the account or workspace, or the workspace is not eligible.

1. Confirm the secondary workspace is eligible. Serverless compute is available by default in Unity Catalog-enabled workspaces in a supported region. See [Connect to serverless compute](<../../18_Compute/serverless.md>).
2. Check for an account-wide opt-out. In the account console, go to **Settings** → **Feature enablement** and check whether the serverless toggle is present and off.
3. Enable serverless for the scope you need. To enable every eligible workspace, an account admin turns the account-level serverless toggle on. To enable only the secondary workspace, leave the account-level toggle off and have a workspace admin enable serverless from the workspace's **Previews**.
4. If no toggle is available, or serverless still does not run after you enable it, contact your Azure Databricks account team.

`DR_INVALID_CONFIGURATION.OVERLAPPING_EXTERNAL_LOCATIONS`

When managed DR creates a replicated object at its mapped target path in the secondary, Unity Catalog rejects the path because it overlaps storage that already exists there, such as an existing external location, a leftover securable from an earlier or partial setup, a managed location, or the workspace's default (DBFS) storage.

1. Identify what occupies the path.

   In Catalog Explorer, review your external locations, managed storage locations, and external tables and volumes to find the object whose path covers or overlaps the target path.
2. If the conflicting object should not own the path, remove it. A common cause is a leftover external table or external volume from a previous setup; drop it if it is no longer needed. If it is an external location that should not cover the path, remove or redefine it.
3. Otherwise, repoint the failover group's storage mapping to a dedicated, non-overlapping target path. Prefer a specific subpath over a broad bucket root, and avoid the workspace's default (DBFS) storage.

`DR_UNSUPPORTED_FEATURE`

The asset uses a feature that managed DR cannot replicate. The subclass identifies the unsupported feature and appears, for example, as `DR_UNSUPPORTED_FEATURE.ABAC_POLICY`. There are two ways to resolve this error.

1. Remove the unsupported feature from the asset in the primary workspace.
2. If you cannot remove the feature, consider removing the asset from the failover group's [replication scope](#set-up).

`DR_UNSUPPORTED_FEATURE.TABLE_ARCHIVED_FILES`

The table has Delta Lake archival support enabled (`delta.timeUntilArchived`). Managed DR clones every data file, so archived objects must be restored to a hot storage tier and the table property must be unset on the primary before replication can continue. See [Archival support in Azure Databricks](<../../21_Tables/archive_delta/_index.md>).

1. Disable the cloud lifecycle archival policy on the table's storage location so additional files are not archived after you list them.
2. List files that need restore:

   ```sql
   SHOW ARCHIVED FILES FOR <table_name>;
   ```
3. Restore those objects in your cloud provider, then wait until restore completes. See [Restore archived files](<../../21_Tables/archive_delta/_index.md>).
4. Unset the `delta.timeUntilArchived` table property. This only updates metadata so Databricks no longer tracks archival on the table:

   ```sql
   ALTER TABLE <table_name> UNSET TBLPROPERTIES ('delta.timeUntilArchived');
   ```
5. Confirm a full read succeeds, for example `SELECT COUNT(*) FROM <table_name>;`. After that, replication can clone the table.

Be aware that unsetting the property does not restore objects. Restoring objects is a cloud provider operation that must be done manually using cloud provider mechanisms.

For DR concepts and best practices, see [Disaster recovery](<../disaster_recovery/_index.md>).
