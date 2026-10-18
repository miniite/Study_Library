---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/create_service_policy/06_Attach_an_external_service_policy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/create-service-policy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create and attach a service policy - Attach an external service policy

[← Create a SQL policy](<05_Create_a_SQL_policy.md>) · [Verify the policy →](<07_Verify_the_policy.md>) · section 6/8 of [Create and attach a service policy](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - Learn how to create a service policy function and attach it to an AI service registered in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/create-service-policy](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/create-service-policy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

An external service policy sends the content under evaluation to a third-party guardrail vendor and enforces the vendor's `ALLOW` or `DENY` verdict. To use one, open the service's **Policies** tab and click **New policy**, then choose **External** in **Guardrail type** and select or create the Unity Catalog HTTP connection to your vendor's endpoint. Set the **Phase**, **Rank**, optional **Policy configuration**, and **Mode** as for any policy.

You need `MANAGE` on the target service and `USE CONNECTION` on the connection. You don't need a policy function. For the full setup, including the connection fields, the content sent to the vendor, and fail-closed behavior, see [Enforce a partner guardrail with an external service policy](<../external_policies/_index.md>).
