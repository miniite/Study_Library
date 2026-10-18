---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/securable_objects/09_Service"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/securable-objects"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog securable objects reference - Service

[← Function](<08_Function.md>) · [Secret →](<10_Secret.md>) · section 9/15 of [Unity Catalog securable objects reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/15)** - Learn about securable objects in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/securable-objects](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/securable-objects); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Within a [schema](#schema), a **service** is a securable object that represents a governed, invocable AI asset. Services let you manage access to AI traffic with the same privileges you use for data. Unity Catalog supports the following service types, currently in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types):

- **Model services** expose LLM endpoints that you can invoke and share across workspaces. See [Custom model services](<../../12_Unity_Gateway/model_services/_index.md>).
- **Model provider services** store connection details and encrypted credentials for external model providers, so teams can query external models without accessing those credentials. See [Model providers external to Databricks](<../../12_Unity_Gateway/model_provider_services.md>).
- **MCP services** register MCP servers so you can govern which tools agents use. See [MCPs](<../../12_Unity_Gateway/mcp_tools.md>).
- **Agent services** register agents so you can govern who can invoke them. See [Register agents (agent services)](<../../12_Unity_Gateway/agent_services.md>).

The following table summarizes important details about services:

| Detail | Description |
| --- | --- |
| Usage privileges | To invoke a service, a user must have `USE CATALOG` on the parent catalog and `USE SCHEMA` on the parent schema ([usage privileges](<../permissions_concepts/02_Privileges.md#usage-privileges>)), in addition to `EXECUTE` on the service. |
| The `CREATE SERVICE` privilege | Creating a service requires the `CREATE SERVICE` privilege on the parent schema or catalog. |
| The `EXECUTE` privilege | Granting `EXECUTE` on a service allows a user to invoke it. This is the same privilege used for functions and models. |

For more information about governing AI services, see [AI governance in Unity Catalog](<../../28_AI_governance/ai_gateway.md>).
