---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/securable_objects/14_Service_credential"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/securable-objects"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog securable objects reference - Service credential

[← External location](<13_External_location.md>) · [Connection →](<15_Connection.md>) · section 14/15 of [Unity Catalog securable objects reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 14/15)** - Learn about securable objects in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/securable-objects](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/securable-objects); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Within a [metastore](#metastore), a **service credential** is a securable object that stores authentication information for accessing external cloud services. This is unlike [storage credentials](#storage-credential), which govern access to cloud storage.

To create a service credential, a user needs the `CREATE SERVICE CREDENTIAL` privilege on the Unity Catalog metastore.

The `ACCESS` privilege allows a user to use the service credential to access an external service. `CREATE CONNECTION` on a service credential (combined with `CREATE CONNECTION` on the metastore) allows a user to create a connection to an external database using that credential.

For more information about service credentials, see [Create service credentials](<../../06_Data_guides/service_credentials.md>).
