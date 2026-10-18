---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/securable_objects/15_Connection"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/securable-objects"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog securable objects reference - Connection

[← Service credential](<14_Service_credential.md>) · [overview ↑](<_index.md>) · section 15/15 of [Unity Catalog securable objects reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 15/15)** - Learn about securable objects in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/securable-objects](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/securable-objects); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Within a [metastore](#metastore), a **connection** is a securable object that stores the endpoint and credentials needed to access an external system. Connections support the following scenarios:

- [Query federation](<../../06_Data_guides/database_federation/_index.md>)
- [Catalog federation](<../../06_Data_guides/catalog_federation.md>)
- [Managed ingestion](<../../06_Data_guides/managed_ingestion.md>)
- [JDBC access](<../../06_Data_guides/jdbc_connection/_index.md>)
- [HTTP services](<../../06_Data_guides/http/_index.md>)

To create a connection, a user needs the `CREATE CONNECTION` privilege on the Unity Catalog metastore. If the connection uses a [service credential](#service-credential), the user also needs `CREATE CONNECTION` on that service credential.

The `USE CONNECTION` privilege allows a user to list and view connection details and use the connection for its supported scenario.

For more information, see [Unity Catalog connections](<../../06_Data_guides/uc_connections.md>).

## Share

Within a [metastore](#metastore), a **share** is a securable object in OpenSharing that represents a logical grouping of data assets (tables, views, and volumes). A [provider](#provider) can then make the share available to external [recipients](#recipient).

The `SELECT` privilege on a share is granted to a recipient (not to individual users) to allow that recipient to read the assets in the share. To create a share, a user needs the `CREATE SHARE` privilege on the Unity Catalog metastore.

For more information about shares, see [Create shares for OpenSharing](<../../10_Data_sharing/create_share/_index.md>).

## Provider

Within a [metastore](#metastore), a **provider** is a securable object in OpenSharing that represents an external organization that has shared data with your organization. Provider objects are created in the recipient's Unity Catalog metastore. The `USE PROVIDER` privilege allows a user to view all providers and their shares, and, combined with `CREATE CATALOG`, to mount a shared catalog without requiring the metastore admin role.

To create a provider, a user needs the `CREATE PROVIDER` privilege on the Unity Catalog metastore.

For more information about providers, see [What is OpenSharing?](<../../10_Data_sharing/opensharing/_index.md>).

## Recipient

Within a [metastore](#metastore), a **recipient** is a securable object in OpenSharing that represents an external organization or group of users that a provider shares data with. Recipient objects are created in the provider's Unity Catalog metastore. No privileges can be granted on a recipient object itself. Access to shared data is controlled by granting `SELECT` on a [share](#share) to the recipient.

To create a recipient, a user needs the `CREATE RECIPIENT` privilege on the Unity Catalog metastore.

For more information about recipients, see [Create data recipients for OpenSharing (Databricks-to-Databricks sharing)](<../../10_Data_sharing/create_recipient.md>).

## Clean room

Within a [metastore](#metastore), a **clean room** is a securable object that provides a secure environment for collaborating with other organizations on shared data without either party exposing their underlying data to the other.

To create a clean room, a user needs the `CREATE CLEAN ROOM` privilege on the Unity Catalog metastore.

The `EXECUTE CLEAN ROOM TASK` privilege allows a user to run notebooks inside the clean room and view clean room details. The `MODIFY CLEAN ROOM` privilege allows a user to update the clean room, including adding or removing data assets, notebooks, and comments.

For more information about clean rooms, see [What is Azure Databricks Clean Rooms?](<../../10_Data_sharing/clean_rooms/_index.md>).
