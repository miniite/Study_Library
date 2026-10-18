---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/privileges_reference/26_Detailed_Unity_Catalog_privileges"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog privileges reference - Detailed Unity Catalog privileges reference - CREATE SERVICE

[← Detailed Unity Catalog privileges reference - CREATE SECRET](<25_Detailed_Unity_Catalog_privileges.md>) · [Detailed Unity Catalog privileges reference - CREATE SERVICE CREDENTIAL →](<27_Detailed_Unity_Catalog_privileges.md>) · section 26/57 of [Unity Catalog privileges reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 26/57)** - Learn about each privilege in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/privileges-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **Applicable container objects: `SCHEMA`, `CATALOG`**

Allows a user to create a service in a [schema](<../securable_objects/04_Schema.md#schema>) on which `CREATE SERVICE` is granted. Services include [model services](<../../12_Unity_Gateway/model_services/_index.md>), [model provider services](<../../12_Unity_Gateway/model_provider_services.md>), [MCP services](<../../12_Unity_Gateway/mcp_tools.md>), and [agent services](<../../12_Unity_Gateway/agent_services.md>). Following the principle of least privilege, Databricks recommends granting `CREATE SERVICE` at the schema level. You can also grant `CREATE SERVICE` on a [catalog](<../securable_objects/03_Catalog.md#catalog>) to allow a user to create services in any existing or future schema in the catalog.

The user must also have the `USE CATALOG` privilege on the catalog and `USE SCHEMA` on the schema where the service is created.
