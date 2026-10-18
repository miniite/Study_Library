---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/hms_federation_internal/02_Step_2_Create_external_locations_f"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/hms-federation-internal"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable Hive metastore federation for a legacy workspace Hive metastore - Step 2: Create external locations for data in your internal legacy Hive metastore

[← Requirements + Step 1: Connect Unity Catalog to your Hive metastore](<01_Requirements_Step_1_Connect_Unity.md>) · [Step 3: Create a foreign catalog →](<03_Step_3_Create_a_foreign_catalog.md>) · section 2/3 of [Enable Hive metastore federation for a legacy workspace Hive metastore](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to enable Hive metastore federation for internal Azure Databricks workspace Hive metastores. Hive metastore federation enables you to use Unity Catalog to govern tables that are registered in a Hive metastore.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/hms-federation-internal](https://learn.microsoft.com/en-us/azure/databricks/query-federation/hms-federation-internal); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this step, you configure an external location in Unity Catalog to govern access to the cloud storage locations that hold the data registered in your legacy internal Hive metastore.

[External locations](<../cloud_storage/_index.md>) are Unity Catalog securable objects that associate [storage credentials](<../cloud_storage/_index.md>) with cloud storage container paths.

### Options for creating the external location

The process that Databricks recommends for creating an external location in Unity Catalog depends on your situation:

- If you are federating an internal Databricks Hive metastore that stores data in [DBFS mounts](<../mounts.md>) or [DBFS root](<../dbfs_root.md>), create the external location using [Catalog Explorer](<../external_locations_adls/_index.md>) or [SQL](<../external_locations_adls/_index.md>) and use the **Copy from DBFS mount** option. Also, see [Connect to a DBFS root external location (legacy)](<../external_locations_dbfs_root.md>).

### Enable fallback mode on external locations

As soon as you create an external location in Unity Catalog, access to the path represented by that external location is enforced by Unity Catalog permissions when you run queries on Unity Catalog-enabled compute. This can interrupt existing workloads that don't have the correct Unity Catalog permissions to access the path.

When an external location is in fallback mode, the system first checks the querying principal's Unity Catalog permissions on the location, and if that doesn't succeed, falls back to using existing cluster- or notebook-scoped credentials, such as instance profiles or Apache Spark configuration properties, so that your existing workloads continue to run uninterrupted.

Fallback mode is convenient when you are in the process of migrating your legacy workload. Once you've updated your workloads to run successfully using Unity Catalog permissions, you should disable fallback mode to prevent legacy cluster-scoped credentials from being used to bypass Unity Catalog data governance.

You can enable fallback mode using Catalog Explorer or the Unity Catalog external locations REST API.

**Permissions required**: Owner of the external location.

#### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. On the **Quick access** page, click **External data >**.
3. Select the external location you want to update.
4. Turn on the **Fallback mode** toggle and click **Enable** to confirm.

#### API

The following curl examples show how to enable fallback mode when you create an external location and when you update an existing external location.

Creating a new external location:

```bash
curl -X POST -H 'Authorization: Bearer <token>' \
https://<workspace-URL>/api/2.1/unity-catalog/external-locations \
--data
'{
  "name": "fallback_mode_enabled_external_location",
  "url": "abfss://container-name@storage-account.dfs.core.windows.net/external_location_container/url",
  "credential_name": "external_location_credential",
  "fallback": true
  "skip_validation": true
}'
```

Updating an external location:

```bash
curl -X PATCH \
-H 'Authorization: Bearer <token>' \
-H 'Content-Type: application/json' \
https://<workspace-URL>/api/2.1/unity-catalog/external-locations/<external-location-name> \
--data
 '{
   "comment": "fallback mode enabled",
   "fallback": true
  }'
```
