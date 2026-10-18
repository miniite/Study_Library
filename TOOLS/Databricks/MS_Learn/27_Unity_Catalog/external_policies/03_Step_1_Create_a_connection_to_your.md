---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/external_policies/03_Step_1_Create_a_connection_to_your"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/external-policies"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enforce a partner guardrail with an external service policy - Step 1: Create a connection to your vendor

[← Before you begin](<02_Before_you_begin.md>) · [Step 2: Attach the external service policy →](<04_Step_2_Attach_the_external_service.md>) · section 3/8 of [Enforce a partner guardrail with an external service policy](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Enforce a third-party guardrail on AI model services and MCP services with an external service policy in Unity Catalog, using a Unity Catalog HTTP connection to your guardrail vendor.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/external-policies](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/external-policies); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The connection is a Unity Catalog object that stores your vendor's endpoint and credentials. You can create it in either of two ways:

- **While you attach the policy**: in the policy form, select **Create new connection**. This is the quickest option for a single guardrail.
- **Ahead of time**: create an HTTP connection with OAuth machine-to-machine authentication in Catalog Explorer or with `CREATE CONNECTION`, then select **Use existing connection** in the policy form. Use this option when several policies share one endpoint, or when a different team manages the vendor credentials. See [Create a connection to the external service](<../../06_Data_guides/http/_index.md>).

When you create the connection from the policy form, enter the following:

| Field | Description |
| --- | --- |
| **Connection name** | A name for the Unity Catalog connection, for example `external_guardrail`. |
| **Catalog** and **Schema** | Where the connection is stored in Unity Catalog. |
| **Host** | Your vendor's host, including the scheme, for example `https://api.example.com`. |
| **API path** (optional) | A path on that host, for example `/ai-security/v1`. |
| **Auth type** | Always **OAuth M2M**. This field can't be changed. |
| **Client ID** and **Client secret** | The service account credentials your vendor issued. |
| **Token endpoint** | Your vendor's OAuth token URL, for example `https://api.example.com/oidc/v1/token`. |
| **OAuth scope** (optional) | Space-separated scopes, if your vendor requires them, for example `guardrail.read guardrail.scan`. |

Vendors typically serve many policies from one endpoint and tell them apart with the policy configuration you set in Step 2. You usually create one connection per vendor endpoint, not one per policy.
