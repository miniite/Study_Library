---
id: "TOOLS/Databricks/MS_Learn/25_Administration/managed_disaster_recovery/02_What_gets_replicated"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/managed-disaster-recovery"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Managed disaster recovery - What gets replicated

[← What is managed disaster recovery?](<01_What_is_managed_disaster_recovery.md>) · [Configuration prerequisites →](<03_Configuration_prerequisites.md>) · section 2/11 of [Managed disaster recovery](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/11)** - Use managed disaster recovery to replicate your Azure Databricks deployment across regions and fail over from the account console.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/managed-disaster-recovery](https://learn.microsoft.com/en-us/azure/databricks/admin/managed-disaster-recovery); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Managed DR can replicate the following on every replication cycle. Both categories are optional, so you can enable either or both Unity Catalog metadata and data as well as workspace assets.

### Unity Catalog metadata and data

| Object | Notes |
| --- | --- |
| Unity Catalog managed tables in Delta Lake | Data and metadata. See [Limitations](#limitations). |
| External tables | Metadata only. See [Limitations](#limitations). |
| External volumes | Metadata only. |
| Views |  |
| Functions |  |
| Permission grants |  |

The catalog's isolation mode is also replicated. If the source catalog is open, its replica is open. If the source catalog is isolated and bound to the primary workspace, the replica is isolated and bound to the secondary workspace.

### Workspace assets

Workspace assets are replicated along with their ACLs.

| Object | Notes |
| --- | --- |
| Notebooks |  |
| Jobs | Job schedules in the secondary are paused. |
| SQL warehouses | Replicated in `STOPPED` state. |
| Clusters | Replicated in `TERMINATED` state. Also includes compute policies, instance profiles, and global init scripts. |
| Draft AI/BI dashboards |  |
| Files |  |
| Folders | Does not include Git folders. |
| Queries | Includes queries created and saved in the SQL editor. |
| Libraries |  |

## Ownership of replicated objects

When managed DR creates a replicated securable (catalog, schema, table, view, function, or volume) in the secondary, the initial owner is the Azure Databricks service principal that runs the replication, because Unity Catalog assigns ownership to the identity that creates the object. Managed DR then transfers ownership of the replica to match the owner of the corresponding securable in the primary.

If the owner of a securable in the primary is a user who has been deleted from the account, managed DR cannot transfer ownership to a principal that no longer exists. In this case, the replica securable keeps the Azure Databricks service principal as its owner. To resolve this, assign a valid owner to the securable in the primary and let DR replicate it.

## Requirements

To set up managed DR, you must have the following:

- A workspace on the [Premium plan](https://databricks.com/product/pricing/platform-addons) in both the primary and secondary regions.

- The Mission Critical workspace add-on enabled on both workspaces. See [Enable Mission Critical on both workspaces](#enable-mission-critical).
- Serverless compute enabled on both workspaces. Serverless compute is available by default in most Unity Catalog-enabled workspaces. See [Connect to serverless compute](<../../18_Compute/serverless.md>).
- Account admin role with **ALL PRIVILEGES** on every external location used by the catalogs you plan to replicate.
