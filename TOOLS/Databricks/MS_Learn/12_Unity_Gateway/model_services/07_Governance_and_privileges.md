---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/model_services/07_Governance_and_privileges"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/model-services"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Custom model services - Governance and privileges

[← Delete a model service](<06_Delete_a_model_service.md>) · [overview ↑](<_index.md>) · section 7/7 of [Custom model services](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/7)** - Create and manage custom model services in Unity Catalog to route inference requests, configure fallbacks, grant access, and monitor usage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/model-services](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/model-services); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

As a Unity Catalog securable object, a model service:

- **Lives in a catalog and schema**, where it inherits schema settings such as workspace bindings.
- **Carries standard Unity Catalog metadata**, such as name, owner, comment, and tags.
- **Is governed by Unity Catalog privileges**, so you grant access using the same `GRANT` and `REVOKE` statements you use for tables, functions, and models.
- **Is discoverable in Catalog Explorer**, alongside the rest of your Unity Catalog assets.

The following privileges apply:

| Privilege | Description |
| --- | --- |
| `USE CATALOG`, `USE SCHEMA` | Access the catalog and schema that contain the model service. Required for all operations. |
| `CREATE SERVICE` | Create model services in a schema. Granted on the catalog or schema. |
| `EXECUTE` | Query a model service. |
| `MANAGE` | Modify or delete a model service and manage its grants. The owner has a superset of `MANAGE`. |

Model services use definer's privileges. Azure Databricks evaluates a query against the *owner's* privileges rather than the caller's. When a user queries a model service, Azure Databricks checks that the owner has `EXECUTE` on the referenced destinations, such as the underlying models and any [model providers](<../model_provider_services.md>). The caller does not need direct access to those destinations.

## Limitations

The following capabilities are not supported:

- Creating and managing model services with SQL.
- Discovering model services with only the `BROWSE` privilege.
- Global search for model services.

## Additional resources

- [Query model services](<../query_model_services.md>)
- [Discover and govern access to model services](<../govern_model_services.md>)
- [Integrate with coding agents](<../coding_agent_quickstart.md>)
- [Track model service and provider lineage](<../ai_gateway_service_lineage.md>)
