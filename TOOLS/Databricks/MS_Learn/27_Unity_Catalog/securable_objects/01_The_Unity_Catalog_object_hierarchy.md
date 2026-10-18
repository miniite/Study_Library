---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/securable_objects/01_The_Unity_Catalog_object_hierarchy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/securable-objects"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog securable objects reference - The Unity Catalog object hierarchy

[← overview](<_index.md>) · [Metastore →](<02_Metastore.md>) · section 1/15 of [Unity Catalog securable objects reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/15)** - Learn about securable objects in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/securable-objects](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/securable-objects); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Securable objects in Unity Catalog are hierarchical. This hierarchical structure provides the foundation for access control in Unity Catalog.

The [metastore](#metastore) is the top-level securable object. Within this metastore, your data assets live in a three-level namespace that defines its [catalog](#catalog), [schema](#schema), and type of asset, such as [table](#table) (`catalog.schema.table`). The following diagram highlights these securable objects.

![Unity Catalog object hierarchy, focused on data objects](<../../_media/object_hierarchy_data_objects_4d0311_b59859.png>)

The preceding diagram shows the following:

- [**Catalogs**](#catalog) are the top-level layer for your data assets. Catalogs exist directly under the metastore. They are used to organize your data and AI assets, typically by organizational units or software development lifecycle scopes.
  - [**Schemas**](#schema) exist within catalogs. They organize data and AI assets into categories that are more granular than catalogs. A schema may represent a single use case, project, or team sandbox.
    - [**Tables**](#table) are collections of structured data organized by rows and columns.
    - [**Views**](#view) are saved queries against other tables or views.
    - [**Volumes**](#volume) represent collections of unstructured data in cloud object storage.
    - [**Functions**](#function) are units of reusable logic that return a scalar value or set of rows.
    - [**Models**](#model) are versioned or unversioned AI models registered in Unity Catalog.
    - [**Services**](#service) are governed, invocable AI assets, such as model services and MCP services.
    - [**Secrets**](#secret) store sensitive values, such as credentials and tokens, that you can govern in Unity Catalog and reference without exposing the value.

There are also many other securable objects in Unity Catalog. All of these objects exist directly under the metastore. The following diagram highlights these securable objects.

![Unity Catalog object hierarchy, focused on non-data objects](<../../_media/object_hierarchy_non_data_objects_75bab4_694cbd.png>)

These securable objects can be broadly categorized into two groups. The first group includes objects that manage access to cloud storage and other external data sources and services:

- [**Storage credentials**](#storage-credential) are objects that represent the authentication information required to access a specific path in cloud storage.
- [**External locations**](#external-location) are objects that represent a specific path in cloud storage. It also includes a reference to the storage credential required to access that path.
- An [**external metadata**](#external-metadata) object is used to define custom data lineage relationships for systems that operate outside of Unity Catalog.
- [**Service credentials**](#service-credential) are objects that represent the authentication information required to access external cloud services.
- [**Connections**](#connection) are objects that represent a connection to an external database system.

The second group includes objects that manage access to data and AI asset sharing across metastore or organizational boundaries:

- [**Shares**](#share) are objects that represent a logical grouping of data assets that you intend to share with external [recipients](#recipient).
- [**Providers**](#provider) are objects that represent an external organization or group of users that has shared data with your organization.
- [**Recipients**](#recipient) are objects that represent an external organization or group of users that a [provider](#provider) shares data with.
- [**Clean rooms**](#clean-room) are objects that represent a secure environment for collaborating with other organizations without exposing underlying data.

The following sections describe each securable object in greater detail.
