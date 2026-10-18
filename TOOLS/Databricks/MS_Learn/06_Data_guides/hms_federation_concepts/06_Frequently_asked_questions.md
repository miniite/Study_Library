---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/hms_federation_concepts/06_Frequently_asked_questions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/hms-federation-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Hive metastore federation: enable Unity Catalog to govern tables registered in a Hive metastore - Frequently asked questions

[← How do you use Hive metastore federation during migration to Unity Catalog?](<05_How_do_you_use_Hive_metastore_fede.md>) · [Requirements and feature support →](<07_Requirements_and_feature_support.md>) · section 6/7 of [Hive metastore federation: enable Unity Catalog to govern tables registered in a Hive metastore](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Learn about Hive metastore federation, the Azure Databricks feature that enables you to use Unity Catalog to govern tables that are registered in a Hive metastore.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/hms-federation-concepts](https://learn.microsoft.com/en-us/azure/databricks/query-federation/hms-federation-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following sections provide more detailed information about Hive metastore federation.

### What is fallback mode?

*Fallback mode* is a setting on external locations that you can use to bypass Unity Catalog permission checks during migration to Unity Catalog. Setting it ensures that workloads that haven't yet been migrated are not impacted during the setup phase.

Unity Catalog gains access to cloud storage using external locations, which are securable objects that define a path and a credential to access your cloud storage account. You can issue permissions on them, like `READ FILES`, to govern who can use the path. One challenge during the migration process is that you might not want Unity Catalog to start governing all access to the path immediately, for example, when you have existing, unmigrated workloads that reference the path.

Fallback mode allows you to delay the strict enforcement Unity Catalog access control on external locations. When fallback mode is enabled, workloads that access a path are first checked against Unity Catalog permissions, and if they fail, fall back to using cluster- or notebook-scoped credentials, such as instance profiles or Apache Spark configuration properties. This allows existing workloads to continue using their current credential.

Fallback mode is intended only for use during migration. You should turn it off when all workloads have been migrated and you are ready to enforce Unity Catalog access controls.

#### Query audit log for fallback usage

Use the following query to check if any access to the external location used fallback mode in the last 30 days. If there is no fallback-mode access in your account, Databricks recommends turning off fallback mode.

```sql
SELECT event_time, user_identity, action_name, request_params, response, identity_metadata
FROM system.access.audit
WHERE
request_params.fallback_enabled = 'true' AND
request_params.path LIKE '%some-path%' AND
event_time >= current_date() - INTERVAL 30 DAYS
LIMIT 10
```

### What are authorized paths?

When you create a foreign catalog that is backed by Hive metastore federation, you are prompted to provide *authorized paths* to the cloud storage where the Hive metastore tables are stored. Any table that you want to access using Hive metastore federation must be covered by these paths. Databricks recommends that your authorized paths be sub-paths that are common across a large number of tables. For example, if you have tables at `abfss://container@storageaccount.dfs.core.windows.net/bucket/table1`, `./bucket/table2`, and `./bucket/table3`, you should provide `abfss://container@storageaccount.dfs.core.windows.net/bucket/` as an authorized path.

You can modify the authorized paths for an existing catalog if you are the catalog owner, or you have the `MANAGE` privilege on the catalog.

To edit authorized paths for an existing catalog:

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. In the **Catalog** pane, find and click the federated catalog.
3. On the catalog details page, click the ![Kebab menu icon.](<../../_media/overflowicon_bbbd31_68ea7c.svg>) icon and select **Edit authorized paths**.
4. Add or remove paths as needed.
5. Click **Save**.

You can use [UCX](<../../27_Unity_Catalog/ucx/_index.md>) to help you identify the paths that are present in your Hive metastore.

Authorized paths add an extra layer of security on foreign catalogs that are backed by Hive metastore federation. They enable the catalog owner to apply guardrails to the data that users can access using federation. This is useful if your Hive metastore allows users to update metadata and arbitrarily alter table locations—updates that would otherwise be synchronized into the foreign catalog. In this scenario, users could potentially redefine tables that they already have access to so that they point to new locations that they would otherwise not have access to.

### Can I federate Hive metastores using UCX?

UCX, the Databricks Labs project for migrating Azure Databricks workspaces to Unity Catalog, includes utilities for enabling Hive metastore federation:

- `enable-hms-federation`
- `create-federated-catalog`

See the [project readme in GitHub](https://github.com/databrickslabs/ucx/blob/main/README.md). For an introduction to UCX, see [Use the UCX utilities to upgrade your workspace to Unity Catalog](<../../27_Unity_Catalog/ucx/_index.md>).

For information about refreshing metadata for all catalog federation types, see [What is catalog federation?](<../catalog_federation.md#refresh-metadata>).
