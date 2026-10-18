---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/privileges_reference/57_Privileges_that_apply_only_to_Open"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog privileges reference - Privileges that apply only to OpenSharing or Databricks Marketplace

[← Detailed Unity Catalog privileges reference - WRITE VOLUME](<56_Detailed_Unity_Catalog_privileges.md>) · [overview ↑](<_index.md>) · section 57/57 of [Unity Catalog privileges reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 57/57)** - Learn about each privilege in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This section provides details about the privileges that apply only to OpenSharing.

### CREATE PROVIDER

- **Applicable container objects: Unity Catalog metastore**

Allows a user to create an OpenSharing [provider](<../securable_objects/15_Connection.md#provider>) object in the [metastore](<../securable_objects/02_Metastore.md#metastore>). A provider identifies an organization or group of users that shares data using OpenSharing. Provider objects are created by a user in the [recipient](<../securable_objects/15_Connection.md#recipient>)'s Databricks account. See [What is OpenSharing?](<../../10_Data_sharing/opensharing/_index.md>).

### CREATE RECIPIENT

- **Applicable container objects: Unity Catalog metastore**

Allows a user to create an OpenSharing [recipient](<../securable_objects/15_Connection.md#recipient>) object in the [metastore](<../securable_objects/02_Metastore.md#metastore>). A recipient identifies an organization or group of users that receives shared data using OpenSharing. Recipient objects are created by a user in the [provider](<../securable_objects/15_Connection.md#provider>)'s Databricks account. See [What is OpenSharing?](<../../10_Data_sharing/opensharing/_index.md>).

### CREATE SHARE

- **Applicable container objects: Unity Catalog metastore**

Allows a user to create a [share](<../securable_objects/15_Connection.md#share>) in the [metastore](<../securable_objects/02_Metastore.md#metastore>). A share is a logical grouping of [tables](<../securable_objects/05_Table.md#table>) and other assets that a [provider](<../securable_objects/15_Connection.md#provider>) intends to share using OpenSharing.

### SET SHARE PERMISSION

- **Applicable container objects: Unity Catalog metastore**

In OpenSharing, `SET SHARE PERMISSION` allows a [provider](<../securable_objects/15_Connection.md#provider>) user to set permissions on a [share](<../securable_objects/15_Connection.md#share>), including granting [recipient](<../securable_objects/15_Connection.md#recipient>) access and transferring ownership. To grant a [recipient](<../securable_objects/15_Connection.md#recipient>) access to a [share](<../securable_objects/15_Connection.md#share>), the user must also have `USE SHARE`, and either `USE RECIPIENT` or ownership of the [recipient](<../securable_objects/15_Connection.md#recipient>) object. To transfer ownership of a [share](<../securable_objects/15_Connection.md#share>), the user must also have `USE SHARE`.

### USE MARKETPLACE ASSETS

- **Applicable container objects: Unity Catalog metastore**

*Enabled by default for all Unity Catalog [metastores](<../securable_objects/02_Metastore.md#metastore>).* In Databricks Marketplace, `USE MARKETPLACE ASSETS` allows a user to get or request access to data products in Marketplace listings. It also allows a user to access the read-only [catalog](<../securable_objects/03_Catalog.md#catalog>) that is created when a [provider](<../securable_objects/15_Connection.md#provider>) shares a data product.

Without this privilege, users must have the `CREATE CATALOG` and `USE PROVIDER` privileges, or the metastore admin role. Granting `USE MARKETPLACE ASSETS` instead allows administrators to limit the number of users with those more powerful privileges.

### USE PROVIDER

- **Applicable container objects: Unity Catalog metastore**

In OpenSharing, `USE PROVIDER` allows a [recipient](<../securable_objects/15_Connection.md#recipient>) user to view all [providers](<../securable_objects/15_Connection.md#provider>) in the [metastore](<../securable_objects/02_Metastore.md#metastore>) and their associated [shares](<../securable_objects/15_Connection.md#share>) (read-only). Combined with `CREATE CATALOG`, `USE PROVIDER` also allows a [recipient](<../securable_objects/15_Connection.md#recipient>) user who is not a metastore admin to mount a [share](<../securable_objects/15_Connection.md#share>) as a [catalog](<../securable_objects/03_Catalog.md#catalog>). This allows administrators to limit the number of users with the metastore admin role.

### USE RECIPIENT

- **Applicable container objects: Unity Catalog metastore**

In OpenSharing, `USE RECIPIENT` allows a [provider](<../securable_objects/15_Connection.md#provider>) user to view all [recipients](<../securable_objects/15_Connection.md#recipient>) in the [metastore](<../securable_objects/02_Metastore.md#metastore>) (read-only), including recipient details, authentication status, and the [shares](<../securable_objects/15_Connection.md#share>) the [provider](<../securable_objects/15_Connection.md#provider>) has shared with each [recipient](<../securable_objects/15_Connection.md#recipient>). A [provider](<../securable_objects/15_Connection.md#provider>) user does not need to be a metastore admin to use this privilege.

In [Databricks Marketplace](<../../10_Data_sharing/marketplace.md>), `USE RECIPIENT` allows [provider](<../securable_objects/15_Connection.md#provider>) users to view listings and consumer requests in the Provider console.

### USE SHARE

- **Applicable container objects: Unity Catalog metastore**

In OpenSharing, `USE SHARE` allows a [provider](<../securable_objects/15_Connection.md#provider>) user to view all [shares](<../securable_objects/15_Connection.md#share>) in the [metastore](<../securable_objects/02_Metastore.md#metastore>) (read-only), including the assets ([tables](<../securable_objects/05_Table.md#table>) and notebooks) in each [share](<../securable_objects/15_Connection.md#share>) and the [share](<../securable_objects/15_Connection.md#share>)'s [recipients](<../securable_objects/15_Connection.md#recipient>). A [provider](<../securable_objects/15_Connection.md#provider>) user does not need to be a metastore admin to use this privilege.

In [Databricks Marketplace](<../../10_Data_sharing/marketplace.md>), `USE SHARE` allows [provider](<../securable_objects/15_Connection.md#provider>) users to view details about the data shared in a listing.
