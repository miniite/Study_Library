---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/hms_federation_concepts/05_How_do_you_use_Hive_metastore_fede"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/hms-federation-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Hive metastore federation: enable Unity Catalog to govern tables registered in a Hive metastore - How do you use Hive metastore federation during migration to Unity Catalog?

[← How do you set up Hive metastore federation?](<04_How_do_you_set_up_Hive_metastore_f.md>) · [Frequently asked questions →](<06_Frequently_asked_questions.md>) · section 5/7 of [Hive metastore federation: enable Unity Catalog to govern tables registered in a Hive metastore](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Learn about Hive metastore federation, the Azure Databricks feature that enables you to use Unity Catalog to govern tables that are registered in a Hive metastore.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/hms-federation-concepts](https://learn.microsoft.com/en-us/azure/databricks/query-federation/hms-federation-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Hive metastore federation lets you migrate to Unity Catalog incrementally by reducing the need for coordination between teams and workloads. In particular, if you are migrating from your Azure Databricks workspace's internal Hive metastore, the ability to read from and write to both the Hive metastore and the Unity Catalog metastore means that you can maintain “mirrored” metastores during your migration, providing the following benefits:

- Workloads that run against foreign catalogs run in Hive metastore compatibility mode, reducing the cost of code adaptation during migration.
- Each workload can choose to migrate independently of others, knowing that, during the migration period, data will be available in both Hive metastore and Unity Catalog, alleviating the need to coordinate between workloads that have dependencies on one another.

![Diagram that gives overview of HMS federation in the context of migration](<../../_media/hms_federation_migration_overview_448155_a4b0b7.png>)

This section describes a typical workflow for migrating a Azure Databricks workspace's internal legacy Hive metastore to Unity Catalog, with Hive metastore federation easing the transition. It does not apply to migrating an external Hive metastore. Foreign catalogs for external Hive metastores do not support writes.

### Step 1: Federate the internal Hive metastore

In this step, you create a foreign catalog that mirrors your Hive metastore in Unity Catalog. Let's call it `hms_in_uc`.

![Diagram that shows workloads running on the Hive metastore and the existence of the mirrored Unity Catalog foreign catalog, hms_in_uc](<../../_media/federated_catalog_21d439_5c799f.png>)

Note

As part of the federation process, you set up external locations to provide access to the data in cloud storage. In migration scenarios in which some workloads are querying the data using legacy access mechanisms and other workloads are querying the same data in Unity Catalog, the Unity Catalog-managed access controls on external locations can prevent the legacy workloads from accessing the paths to storage from Unity Catalog-enabled compute. You can enable “fallback mode” on these external locations to fall back on any cluster- or notebook-scoped credentials that were defined for the legacy workload. Then when your migration is done, you turn fallback mode off. See [What is fallback mode?](#fallback).

For details, see [Enable Hive metastore federation for a legacy workspace Hive metastore](<../hms_federation_internal/_index.md>).

### Step 2. Run new workloads against the foreign catalog in Unity Catalog

When you have a foreign catalog in place, you can grant SQL analysts and data science consumers access to it and start developing new workloads that point to it. The new workloads benefit from the additional feature set in Unity Catalog, including access controls, search, and lineage.

![Diagram that shows existing workloads running on the Hive metastore and new workloads running on the mirrored Unity Catalog foreign catalog, hms_in_uc](<../../_media/federated_catalog_new_workload_7b0d41_5f56f0.png>)

In this step, you typically do the following:

- Choose Unity Catalog-compatible compute (that is, standard or dedicated compute access modes, SQL warehouses, or serverless compute). See [Requirements and feature support](#support).
- Make the foreign catalog the [default catalog](<../default.md>) on the compute resource or add `USE CATALOG hms_in_uc` to the top of your code. Because schemas and table names in the foreign catalog are exact mirrors of those in the Hive metastore, your code will start referring to the foreign catalog.

### Step 3. Migrate existing jobs to run against the foreign catalog

To migrate existing jobs to query the foreign catalog:

1. Change the default catalog on the job cluster to be `hms_in_uc`, either by setting a property on the cluster itself or by adding `USE CATALOG hms_in_uc` at the top of your code.
2. Switch the job to standard or dedicated access mode compute and upgrade to one of the Databricks Runtime versions that supports Hive metastore federation. See [Requirements and feature support](#support).
3. Ask an Azure Databricks admin to grant the correct Unity Catalog privileges on the data objects in `hms_in_uc` and on any cloud storage paths (included in Unity Catalog external locations) that the job accesses. See [Manage privileges in Unity Catalog](<../../27_Unity_Catalog/manage_privileges/_index.md>).

![Second instance of the diagram that gives an overview of HMS federation in the context of migration](<../../_media/hms_federation_migration_overview_448155_a4b0b7.png>)

### Step 4. Disable direct access to the Hive metastore

Once you've migrated all of your workloads to query the foreign catalog, you no longer need the Hive metastore.

1. Disable direct access to the Hive metastore.

   See [Disable access to the Hive metastore used by your Azure Databricks workspace](<../../27_Unity_Catalog/disable_hms.md>).
2. Prevent users from creating and using clusters that bypass table access control (clusters that use no isolation shared access mode or a legacy custom cluster type) using compute policies and the *Enforce user isolation* workspace setting.

   See [Compute configurations](<../../27_Unity_Catalog/best_practices_4be761/_index.md>) and [Enforce user isolation cluster types on a workspace](<../../25_Administration/enforce_user_isolation.md>).
3. Make the federated catalog the workspace default catalog.

   See [Manage the default catalog](<../default.md>).
