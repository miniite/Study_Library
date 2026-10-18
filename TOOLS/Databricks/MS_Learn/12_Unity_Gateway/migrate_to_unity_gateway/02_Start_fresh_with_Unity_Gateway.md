---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/migrate_to_unity_gateway/02_Start_fresh_with_Unity_Gateway"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/migrate-to-unity-gateway"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate to Unity Gateway - Start fresh with Unity Gateway

[← Requirements](<01_Requirements.md>) · [Migrate existing workloads →](<03_Migrate_existing_workloads.md>) · section 2/3 of [Migrate to Unity Gateway](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Migrate legacy AI Gateway and model serving workloads to Unity Gateway, and route all AI traffic through Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/migrate-to-unity-gateway](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/migrate-to-unity-gateway); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you're new to Unity Gateway or setting up a new account or workspace, start directly on Unity Gateway.

### Step 1: Review access to Azure Databricks-hosted model services

Unity Gateway provides ready-to-use Azure Databricks-hosted model services in the `system.ai` schema. Review who can access them and restrict access where you need to.

By default, all account users have `EXECUTE` on system-provided model services. Every model service also requires `USE CATALOG` on `system` and `USE SCHEMA` on `system.ai`. To apply least privilege, remove broad schema access and grant `EXECUTE` on individual model services. Underlying model permissions don't grant model service access.

| Action | Required permissions |
| --- | --- |
| Query a model service | `EXECUTE` on the model service, plus `USE CATALOG` and `USE SCHEMA` on its catalog and schema. |
| Create a model service | `EXECUTE` on the underlying model, plus `CREATE SERVICE`, `USE CATALOG`, and `USE SCHEMA` where you create the model service. |
| Query an external model provider | `EXECUTE` on the external model provider, plus `USE CATALOG` and `USE SCHEMA` on its catalog and schema. |
| Create an external model provider | `CREATE SERVICE`, `USE CATALOG`, and `USE SCHEMA` where you create the external model provider. |

For governed-tag and attribute-based access, see [GRANT policies](<../../27_Unity_Catalog/grant_policies/_index.md>).

Note

If you were enrolled in the [Foundation Model Unity Catalog Permissions preview](<../model_uc_permissions.md>), permissions set on individual models don't automatically apply to the corresponding model services. Review and reapply your least-privilege grants on the model services.

### Step 2: Enable Enforce Unity Gateway

Turn on the **Enforce Unity Gateway** workspace setting to disable legacy AI Gateway experiences so all generative AI traffic is governed through Unity Catalog. If you don't turn it on, your existing legacy configurations are unchanged.

When you enable enforcement, each product surface behaves as follows:

| Surface | Behavior when enforcement is on |
| --- | --- |
| [Pay-per-token Foundation Models](<../foundation_model_apis.md>) | All pay-per-token traffic must route through a [model service](<../model_services/_index.md>). Azure Databricks-provided pay-per-token serving endpoints (the `databricks-` models) are disabled. |
| [Provisioned Throughput Foundation Models](<../deploy_prov_throughput_foundation_model_apis.md>) | You can no longer create provisioned throughput serving endpoints without Unity Gateway. Existing endpoints stay intact and remain queryable. |
| [External Models](<../external_models/_index.md>) | You can no longer create external model serving endpoints without Unity Gateway. Existing endpoints stay intact and remain queryable. |

To enable the setting:

1. Log in to your Azure Databricks workspace as a workspace admin.
2. Go to **Settings** > **Advanced**.
3. Turn on **Enforce Unity Gateway**.

After enforcement is on, requests to disabled pay-per-token serving endpoints return a `PERMISSION_DENIED` error:

```json
{
  "error_code": "PERMISSION_DENIED",
  "message": "Querying pay-per-token foundation model endpoint 'databricks-gpt-5' is disabled for this workspace. Please use Unity Gateway."
}
```

Warning

Enabling enforcement stops traffic to active legacy endpoints. If your workspace runs legacy workloads, complete [Migrate existing workloads](#migrate-existing-workloads) and validate that traffic has moved before you turn on the setting.

The **Enforce Unity Gateway** setting is available in workspaces that have legacy AI Gateway endpoints. It stays available after their traffic drops to zero, so you can turn it on at the end of your migration. New workspaces have enforcement on by default and don't show the setting. If the setting isn't available in your workspace, contact your Azure Databricks account team after you complete and validate your migration.

When enforcement is on, the following limitations apply because not all products that relied on legacy serving endpoints have migrated to Unity Gateway:

- **AI Search:** Creating AI Search endpoints through Unity Gateway is not yet supported. Knowledge Assistant and Multi-Agent Supervisor agents that depend on AI Search endpoints don't work.
- **`ai_query`:** `ai_query` supports system-provided model services in `system.ai` only, not custom model services.
- **Databricks Apps:** Apps configured with the [model serving endpoint resource](<../../19_Apps/model_serving.md>) (a service principal with access to `system.ai` models) stop working. Grant the service principal `EXECUTE` on the corresponding `system.ai` model services, and update the app to [query model services](<../query_model_services.md>).
