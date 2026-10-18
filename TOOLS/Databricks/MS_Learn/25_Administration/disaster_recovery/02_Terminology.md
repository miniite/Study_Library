---
id: "TOOLS/Databricks/MS_Learn/25_Administration/disaster_recovery/02_Terminology"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/disaster-recovery"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Disaster recovery - Terminology

[← Intra-region high availability guarantees](<01_Intra_region_high_availability_gua.md>) · [Typical recovery workflow →](<03_Typical_recovery_workflow.md>) · section 2/8 of [Disaster recovery](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Design and operate a cross-region disaster recovery plan for Azure Databricks workspaces, covering concepts, strategies, tooling, and test procedures.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/disaster-recovery](https://learn.microsoft.com/en-us/azure/databricks/admin/disaster-recovery); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use these definitions consistently when discussing DR with your team.

Region terminology

### Region terminology

This page uses the following region definitions:

- **Primary region**: The region where users run daily interactive and automated data analytics workloads.
- **Secondary region**: The region where IT teams move workloads temporarily during a primary-region outage.
- **Geo-redundant storage**: Asynchronous cross-region replication of persisted storage. See your cloud's documentation:

  [Geo-redundant storage across regions (Azure)](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy).

Important

Do *not* rely on geo-redundant storage to duplicate Azure Databricks root storage (such as the ADLS (for workspaces created before March 6, 2023, Azure Blob Storage) Azure Databricks creates for each workspace) across regions. To replicate managed table data, use Delta Deep Clone, and for non-Delta data, convert to Delta first where possible.

Deployment status terminology

### Deployment status terminology

This page uses the following deployment-status definitions:

- **Active deployment** (sometimes called *hot deployment*): Users connect to it and run workloads. Jobs and data streams run here on schedule.
- **Passive deployment** (sometimes called *cold deployment*): No processes run here. IT teams keep it ready by automating deployment of code, configuration, and other Azure Databricks objects to it. A passive deployment becomes active *only* when the active deployment goes down.

  Important

  A project can include multiple passive deployments in different regions for additional resilience.

Most teams run one active deployment at a time, the [active-passive](#active-passive) strategy. The less common [active-active](#active-active) strategy runs two simultaneous active deployments.

Disaster recovery industry terminology

### Disaster recovery industry terminology

Define these two industry terms with your team:

- **Recovery point objective (RPO)**: The maximum period of data loss your service can tolerate during a major incident. See [RPO](https://en.wikipedia.org/wiki/IT_disaster_recovery#Recovery_Point_Objective).

  Azure Databricks doesn't store your primary customer data. That lives in ADLS (for workspaces created before March 6, 2023, Azure Blob Storage) or other systems you control. The Azure Databricks control plane stores some objects (such as jobs and notebooks), so the Azure Databricks RPO is the maximum period in which changes to those objects can be lost. You're responsible for defining the RPO for your customer data in ADLS (for workspaces created before March 6, 2023, Azure Blob Storage) and other data sources you control.
- **Recovery time objective (RTO)**: The maximum time within which a business process must be restored after a disaster. See [RTO](https://en.wikipedia.org/wiki/IT_disaster_recovery#Recovery_Time_Objective).

Disaster recovery and data corruption

### Disaster recovery and data corruption

A DR solution does **not** mitigate data corruption. Corrupted data in the primary region is replicated to the secondary region and is corrupted in both regions. To mitigate this kind of failure, use [Delta time travel](<../../21_Tables/history/_index.md>), similar tools, or data backup tools.
