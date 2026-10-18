---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/migrate_to_unity_gateway/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/migrate-to-unity-gateway"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate to Unity Gateway - Requirements

[← overview](<_index.md>) · [Start fresh with Unity Gateway →](<02_Start_fresh_with_Unity_Gateway.md>) · section 1/3 of [Migrate to Unity Gateway](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Migrate legacy AI Gateway and model serving workloads to Unity Gateway, and route all AI traffic through Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/migrate-to-unity-gateway](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/migrate-to-unity-gateway); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- A Azure Databricks workspace enabled for Unity Catalog. See [Enable a workspace for Unity Catalog](<../../27_Unity_Catalog/enable_workspaces.md>).
- Workspace admin access to turn on the **Enforce Unity Gateway** setting.
- Account admin access to query the `system.serving` usage tables when you identify legacy traffic.

## Choose your migration path

Pick the path that matches your situation.

| Your situation | Recommended path |
| --- | --- |
| You don't use AI Gateway, use it only casually, or you're setting up a new account or workspace | [Start fresh with Unity Gateway](#start-fresh-with-unity-gateway). |
| You have active legacy AI Gateway workloads | [Migrate existing workloads](#migrate-existing-workloads). |
| You enrolled in the [Foundation Model Unity Catalog Permissions preview](<../model_uc_permissions.md>) | [Migrate existing workloads](#migrate-existing-workloads), and review your model service permissions. Permissions set on individual models don't automatically grant access to the corresponding model service. |
