---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/unity_catalog/04_Design_storage_credential_strategy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/unity-catalog"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 3: Design Unity Catalog architecture - Design storage credential strategy

[← Design catalog structure](<03_Design_catalog_structure.md>) · [Design external location strategy →](<05_Design_external_location_strategy.md>) · section 4/9 of [Phase 3: Design Unity Catalog architecture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/9)** - Design Unity Catalog architecture to support data governance, access control, and data organization for your Azure Databricks deployment.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/unity-catalog](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/unity-catalog); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Storage credentials are authentication objects that allow Unity Catalog to access cloud storage on behalf of users. They provide a secure way to grant Azure Databricks access to customer-managed cloud storage without sharing long-term credentials with end users.

**When storage credentials are required**

- Creating external locations that point to cloud storage (for example, S3, ADLS Gen2, GCS).
- Accessing customer-managed storage for external tables and volumes.
- Reading data from cloud storage that is not managed by Unity Catalog.

**When storage credentials are not required**

- Accessing Unity Catalog managed tables and volumes (storage managed by Azure Databricks).
- Using default storage in serverless workspaces.

**Azure storage credential architecture**

Azure storage credentials use Azure Azure Databricks Access Connectors, which are managed identity resources. The Access Connector must be granted appropriate permissions on storage accounts using Azure RBAC (for example, Storage Blob Data Contributor role).

The authentication flow:

1. Unity Catalog uses the Access Connector's managed identity
2. Azure validates the managed identity and RBAC permissions
3. Unity Catalog accesses storage on behalf of the user
4. Access is granted or denied based on Azure RBAC roles

**Storage credential design patterns**

- Use separate Access Connectors for different storage accounts or data domains (for example, `uc-prod-sales-connector`, `uc-dev-engineering-connector`).
- Apply least-privilege permissions using Azure RBAC roles.
- Create one storage credential per environment (for example, dev, staging, production).
- Create one storage credential per business unit when data segregation is required.

**Best practices for Azure storage credentials**

- Use separate Access Connectors for different storage accounts or data domains.
- Apply least-privilege permissions using Azure RBAC roles.
- Limit network access using storage firewalls and private endpoints.
- Enable Azure Monitor to audit access to storage accounts.
