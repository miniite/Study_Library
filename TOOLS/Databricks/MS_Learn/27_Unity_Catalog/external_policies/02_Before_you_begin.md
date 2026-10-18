---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/external_policies/02_Before_you_begin"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/external-policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enforce a partner guardrail with an external service policy - Before you begin

[← How external service policies work](<01_How_external_service_policies_work.md>) · [Step 1: Create a connection to your vendor →](<03_Step_1_Create_a_connection_to_your.md>) · section 2/8 of [Enforce a partner guardrail with an external service policy](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/8)** - Enforce a third-party guardrail on AI model services and MCP services with an external service policy in Unity Catalog, using a Unity Catalog HTTP connection to your guardrail vendor.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/external-policies](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/external-policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You need:

- **An endpoint from your guardrail vendor** that implements the Azure Databricks external policy API.
- **OAuth machine-to-machine (M2M) credentials** for that endpoint: a client ID, a client secret, and the vendor's token endpoint URL. OAuth M2M is the only supported authentication method. API keys, basic authentication, and user-to-machine OAuth aren't supported.
- **Permissions to create the connection**: the `CREATE CONNECTION` privilege, plus `USE CATALOG` and `USE SCHEMA` on the catalog and schema where the connection is stored.
- **Permissions to attach the policy**: `MANAGE` on the service you want to govern, `USE CONNECTION` on the connection, and `USE CATALOG` and `USE SCHEMA` on the connection's catalog and schema.

The two sets of permissions can belong to different people. If the person attaching the policy doesn't have `CREATE CONNECTION`, the person who manages the vendor credentials can create the connection ahead of time and grant them `USE CONNECTION`.
