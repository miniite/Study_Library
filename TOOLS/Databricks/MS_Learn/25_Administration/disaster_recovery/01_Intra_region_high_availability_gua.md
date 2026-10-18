---
id: "TOOLS/Databricks/MS_Learn/25_Administration/disaster_recovery/01_Intra_region_high_availability_gua"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/disaster-recovery"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Disaster recovery - Intra-region high availability guarantees

[← overview](<_index.md>) · [Terminology →](<02_Terminology.md>) · section 1/8 of [Disaster recovery](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Design and operate a cross-region disaster recovery plan for Azure Databricks workspaces, covering concepts, strategies, tooling, and test procedures.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/disaster-recovery](https://learn.microsoft.com/en-us/azure/databricks/admin/disaster-recovery); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The rest of this page covers cross-region DR, but Azure Databricks also provides high availability (HA) inside a single region. Understand these guarantees first. They determine whether you need a separate DR strategy.

HA and DR solve different problems:

- **HA** uses availability zone (AZ) redundancy inside a region. If one zone fails, services keep running in the others.
- **DR** uses inter-region replication. You run secondary Azure Databricks workspaces in another region and replicate data and configurations to them, then fail over during a regional outage.

If you don't need multi-region DR, Azure Databricks HA might be enough. HA avoids cross-region complexity but doesn't protect against a full-region outage. If you rely on HA alone for DR, verify your cloud region's separation and redundancy.

Intra-region HA guarantees cover the control plane and the compute plane.

Availability of the Azure Databricks control plane

### Availability of the Azure Databricks control plane

The Azure Databricks control plane is resilient to zone failures and recovers automatically within approximately 15 minutes of a zone failure. Regular zone-failure testing validates this.

All stateless control plane services can lose individual VMs, or all VMs in an entire zone, without taking the service down. Workspace data is stored in databases replicated across zones in the region. Storage accounts that serve Databricks Runtime images are also redundant inside the region, and all regions have secondary storage accounts that take over when the primary is down.

Note

The control plane guarantees above apply to Azure Databricks-managed infrastructure. You are responsible for compute-plane zone redundancy, for example, choosing zone-redundant storage for the workspace root bucket and using instance pools that span availability zones.

Some Azure regions use a control plane deployed in a paired region. See [Azure Databricks regions](https://learn.microsoft.com/en-us/azure/databricks/resources/supported-regions).

Zone failure resilience supports at most one zone being down, and is only available in Azure regions that support multiple zones.

Availability of the compute plane

### Availability of the compute plane

Workspace availability depends on the availability of the control plane.

DBFS root data is not affected if the storage account is configured with Zone-redundant storage (ZRS) or Geo-zone-redundant storage (GZRS). The default is Geo-redundant storage (GRS).

Cluster nodes are pulled from different availability zones by requesting nodes from the Azure compute provider, assuming sufficient capacity in the remaining zones. If a node is lost, the cluster manager requests replacement nodes from the Azure compute provider, which pulls them from the available AZs. The exception is when the driver node is lost. In that case, the cluster manager restarts the job and cluster.

To confirm multi-AZ support, see the [Azure regions list](https://learn.microsoft.com/en-us/azure/reliability/regions-list). For compute plane multi-AZ resilience, use Zone-redundant storage.
