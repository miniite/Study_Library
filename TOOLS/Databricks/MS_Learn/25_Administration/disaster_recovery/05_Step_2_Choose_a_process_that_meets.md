---
id: "TOOLS/Databricks/MS_Learn/25_Administration/disaster_recovery/05_Step_2_Choose_a_process_that_meets"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/disaster-recovery"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Disaster recovery - Step 2: Choose a process that meets your business needs

[← Step 1: Understand your business needs](<04_Step_1_Understand_your_business_ne.md>) · [Step 3: Prep workspaces and do a one-time copy →](<06_Step_3_Prep_workspaces_and_do_a_on.md>) · section 5/8 of [Disaster recovery](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Design and operate a cross-region disaster recovery plan for Azure Databricks workspaces, covering concepts, strategies, tooling, and test procedures.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/disaster-recovery](https://learn.microsoft.com/en-us/azure/databricks/admin/disaster-recovery); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Default to [managed disaster recovery](<../managed_disaster_recovery/_index.md>).** It handles workspace replication, Unity Catalog metadata, managed-table data, and failover orchestration without custom scripts. Use the DIY guidance below only if you fall outside its scope, for example, resources managed DR doesn't replicate, active-active topologies, cross-cloud replication, or fine-grained control over the replication pipeline.

A DIY solution must replicate the correct data across the control plane, compute plane, and data sources. Redundant workspaces map to different control planes in different regions, so you keep them in sync with a script-based solution, either [a synchronization tool or a CI/CD workflow](#tooling). For the data itself, most teams use Azure Databricks jobs (often scheduled) or [Delta Deep Clone](<../../21_Tables/clone_2e9b9b/_index.md>) to copy tables between regions. You don't need to sync data from within the compute plane (such as from Databricks Runtime workers).

If you use the VNet injection feature (not available with all subscription and deployment types), deploy networks consistently in both regions using template-based tooling like [Terraform](<../../23_Developers/terraform/_index.md>).

Replicate your data sources across regions as needed.

DR solutions typically involve two (or more) workspaces. Choose between the following strategies based on the disruption length you must tolerate, operational effort, and the cost to fail back to the primary region.

General best practices

### General best practices

General best practices for a successful DR plan include:

1. Understand which processes are critical to the business and must run in DR.
2. Clearly identify which services are involved, which data is being processed, what the data flow is, and where it is stored.
3. Isolate the services and data as much as possible. For example, create a special cloud storage container for the DR data or move Azure Databricks objects needed during a disaster to a separate workspace.
4. You are responsible for maintaining integrity between primary and secondary deployments for objects not stored in the Azure Databricks control plane.
5. For data sources, use native Azure tools to replicate data to your DR regions where possible.

Warning

Don't store data in the root ADLS (for workspaces created before March 6, 2023, Azure Blob Storage) used for DBFS root access. DBFS root storage is unsupported for production customer data. Azure Databricks also recommends against storing libraries, configuration files, or init scripts there.

Active-passive solution strategy

### Active-passive solution strategy

This section focuses on the active-passive strategy because it's the most common, the simplest, and the most cost-effective. An active-passive solution syncs data and object changes from your active deployment to a passive deployment in a secondary region. During a DR event, the passive deployment becomes active.

Two common variants:

- **Unified (enterprise-wide)**: One set of active and passive deployments supports the entire organization.
- **By department or project**: Each domain maintains its own DR solution with primary and secondary regions tailored to its needs.

You can also use a passive deployment for read-only workloads, such as user queries, that don't modify data or Azure Databricks objects.

Active-active solution strategy

### Active-active solution strategy

In an active-active solution, all data processes run in both regions in parallel at all times. Your operations team must mark each job complete only *after* it succeeds in both regions. Objects can't change in production and must follow strict CI/CD promotion from dev/staging to production.

Active-active is the most complex strategy and costs more because jobs run in both regions, but it offers the lowest RTO and RPO.

You can implement active-active enterprise-wide or by department. You don't need a duplicate workspace for every workload. For example, dev or staging workspaces are often easier to reconstruct from a development pipeline than to keep in sync.

Choose your tooling

### Choose your tooling

There are two main approaches for keeping data in sync between workspaces in your primary and secondary regions:

- **Synchronization client that copies from primary to secondary**: A sync client pushes production data and assets from the primary region to the secondary region. Typically, this runs on a scheduled basis, and the schedule frequency depends on your target RTO and RPO.
- **CI/CD tooling for parallel deployment**: For production code and assets, use [CI/CD tooling](<../../23_Developers/terraform/_index.md>) that pushes changes to production systems simultaneously to both regions. For example, when pushing code and assets from staging/development to production, a CI/CD system makes it available in both regions at the same time. The core idea is to treat all artifacts in an Azure Databricks workspace as infrastructure-as-code. Most artifacts could be co-deployed to both primary and secondary workspaces, while some artifacts might need to be deployed only after a DR event. For tools, see [Automation scripts, samples, and prototypes](#automation).

Depending on your needs, you can combine the approaches. For example, use CI/CD for notebook source code, but use synchronization for configuration like pools and access controls.

The following table describes how to handle each type of data with each tooling option.

| Description | How to handle with CI/CD tooling | How to handle with sync tool |
| --- | --- | --- |
| Source code: notebook source exports and source code for packaged libraries | Co-deploy both to primary and secondary. | Synchronize source code from primary to secondary. |
| Users and groups | Manage metadata as config in Git. Alternatively, use the same identity provider (IdP) for both workspaces. Co-deploy user and group data to primary and secondary deployments. | Use [SCIM](<../scim.md>) or other automation for both regions. Manual creation is *not* recommended, but if used must be done for both at the same time. If you use a manual setup, create a scheduled automated process to compare the list of users and groups between the two deployments. |
| Pool configurations | Can be templates in Git. Co-deploy to primary and secondary. However, `min_idle_instances` in secondary must be zero until the DR event. | Pools created with any `min_idle_instances` when they are synced to a secondary workspace using the API or CLI. |
| Job configurations | Use [Databricks Asset Bundles](<../../23_Developers/bundles_ac2b9f.md>) with per-environment targets (for example, `prod` and `dr`) to deploy the same job definition to both regions. For the secondary deployment, set concurrency to zero so the job is staged but doesn't run. Change the concurrency value after the secondary deployment becomes active. | If the jobs run on existing `<interactive>` clusters for some reason, then the sync client needs to map to the corresponding `cluster_id` in the secondary workspace. |
| Access control lists (ACLs) | Can be templates in Git. Co-deploy to primary and secondary deployments for notebooks, folders, and clusters. However, hold the data for jobs until the DR event. | The [Permissions API](https://docs.databricks.com/api/workspace/permissions) can set access controls for clusters, jobs, pools, notebooks, and folders. A sync client needs to map to corresponding object IDs for each object in the secondary workspace. Databricks recommends creating a map of object IDs from primary to secondary workspace while syncing those objects *before* replicating the access controls. |
| Libraries | Include in source code and cluster/job templates. | Sync custom libraries from centralized repositories, DBFS, or cloud storage (can be mounted). |
| [Cluster init scripts](<../../18_Compute/init_scripts.md>) | Include in the source code if you prefer. | For simpler synchronization, store init scripts in the primary workspace in a common folder or in a small set of folders if possible. |
| Mount points | Include in source code if created only through notebook-based jobs or [Command API](https://docs.databricks.com/api/workspace/commandexecution). | Use jobs, which could be run as [Azure Data Factory](https://azure.microsoft.com/services/data-factory/) (ADF) activities. Note that the storage endpoints might change, given that workspaces would be in different regions. This depends a lot on your data DR strategy as well. |
| Table metadata | For Unity Catalog objects (catalogs, schemas, tables, volumes, and grants), co-deploy with the [Databricks Terraform provider](<../../23_Developers/terraform/_index.md>) or [Databricks Asset Bundles](<../../23_Developers/bundles_ac2b9f.md>). For legacy Hive metastore tables, include create-table statements with source code if created through notebook-based jobs or the [Command API](https://docs.databricks.com/api/workspace/commandexecution). | For Unity Catalog objects, read source metadata from [system tables](<../system_tables/_index.md>) or `information_schema` and replicate to the secondary workspace using the [Databricks SDK](<../../23_Developers/sdk_python/_index.md>). For legacy Hive metastore tables, compare metadata definitions between metastores using the [Spark Catalog API](https://github.com/apache/spark/blob/master/python/pyspark/sql/catalog.py) or `SHOW CREATE TABLE` via a notebook or scripts. Underlying storage paths can be region-based and might differ between metastore instances. |
| Secrets | Include in source code if created only through [Command API](https://docs.databricks.com/api/workspace/commandexecution). Note that some secrets content might need to change between the primary and secondary. | Secrets are created in both workspaces via the API. Note that some secrets content might need to change between the primary and secondary. |
| Cluster configurations | Can be templates in Git. Co-deploy to primary and secondary deployments, although the ones in secondary deployment should be terminated until the DR event. | Clusters are created after they are synced to the secondary workspace using the API or CLI. Those can be explicitly terminated if you want, depending on auto-termination settings. |
| Notebook, job, and folder permissions | Can be templates in Git. Co-deploy to primary and secondary deployments. | Replicate using the [Permissions API](https://docs.databricks.com/api/workspace/permissions). |

Choose regions and multiple secondary workspaces

### Choose regions and multiple secondary workspaces

You control when DR triggers and which secondary region you fail over to. You're also responsible for stabilizing the DR environment before resuming normal operations. This typically means creating multiple Azure Databricks workspaces for production and DR, then choosing a secondary failover region.

Before selecting your secondary region, confirm that all the resources and services you depend on (compute types, products, integrations) are available there. Some Azure Databricks services are only available [in specific regions](https://learn.microsoft.com/en-us/azure/databricks/resources/supported-regions).

Also check [data replication](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy) and VM type availability.
