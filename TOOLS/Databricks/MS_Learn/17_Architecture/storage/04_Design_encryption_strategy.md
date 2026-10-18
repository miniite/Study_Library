---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/storage/04_Design_encryption_strategy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/storage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 5: Design storage architecture - Design encryption strategy

[← Design access and authentication strategy](<03_Design_access_and_authentication_s.md>) · [Hub-and-spoke storage design →](<05_Hub_and_spoke_storage_design.md>) · section 4/7 of [Phase 5: Design storage architecture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Design storage architecture for Azure Databricks workspaces and Unity Catalog, including workspace storage, Unity Catalog storage, and encryption strategies.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/storage](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/storage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Customer-managed storage can be encrypted using standard cloud practices. By default, data is encrypted at rest using the cloud provider's encryption and a Azure Databricks-managed key.

### Encryption options

**Databricks-managed keys (default)**

By default, your data is encrypted at rest using the cloud provider's encryption and a Azure Databricks-managed key. This provides baseline encryption with no additional configuration required.

**Customer-managed keys**

For organizations that require customer-managed keys, every cloud supports them. Customer-managed keys are generally used for two purposes:

**Purpose 1: Control plane and managed services encryption**

Encrypt customer data in the Azure Databricks control plane, default storage, and supported serverless services that store customer data at rest (such as AI Search, query results, code, and secrets) with a key under customer control. If the customer removes the key or removes access to the key, all data related to that workspace on the control plane becomes inaccessible.

**Purpose 2: Compute and data plane encryption**

Encrypt customer data on the customer compute and data planes for specific services. Define a customer-managed key for storage encryption purposes so that Azure Databricks uses it to encrypt the root bucket and storage volumes connected to clusters.

### Encryption patterns

**Highly regulated environments**

Use customer-managed keys for both control plane and compute/data plane encryption to maintain full control over encryption keys and meet compliance requirements.

**Standard enterprise deployments**

Use Azure Databricks-managed keys for most workloads, reserving customer-managed keys for production workspaces with sensitive data.

**Multi-tenant deployments**

Consider using separate customer-managed keys for different business units or environments to provide encryption isolation.

## Design storage network security

The network access to cloud storage can be limited as an additional security layer. If credentials are leaked, network access controls prevent their use.

**Network security patterns**

- Use storage firewalls to allow access only from specific virtual networks or subnets.

**Best practices for storage network security**

- Limit storage access to specific virtual networks or subnets.

- Use private endpoints for private connectivity.

- Enable storage service logging to audit access attempts.
- Configure network rules before granting broad storage permissions.
