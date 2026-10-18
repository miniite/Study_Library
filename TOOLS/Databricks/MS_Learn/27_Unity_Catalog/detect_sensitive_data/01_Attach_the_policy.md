---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/detect_sensitive_data/01_Attach_the_policy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/detect-sensitive-data"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Detect sensitive data with a service policy - Attach the policy

[← overview](<_index.md>) · [How the policy works →](<02_How_the_policy_works.md>) · section 1/5 of [Detect sensitive data with a service policy](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Detect sensitive data on AI model services and MCP services with the built-in Sensitive Data Detection service policy in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/detect-sensitive-data](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/service-policies/detect-sensitive-data); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

During the Beta, the policy UI might change. If a label differs from these steps, follow the in-product labels. The **Principals and scope** fields aren't configurable yet: a policy applies to all account users on the service.

You attach Sensitive Data Detection through the Unity Gateway UI, the same way you attach any built-in policy. You need `MANAGE` on the target service. During the Beta, built-in policies are Azure Databricks-managed and don't appear as functions you can browse or grant on in the `system.ai` schema, so there's no `EXECUTE` privilege to set; you select the policy by name in the UI.

1. In the workspace sidebar, click **AI Gateway**.
2. Select the service to govern. A model service on the **Models** tab, a model provider service on the **Providers** tab, or an MCP service on the **MCPs** tab.
3. Open the **Policies** tab, then click **New policy**.
4. Enter a **Name** for the policy.
5. In **Guardrail type**, select **Sensitive Data Detection**.
6. Select the **Classification tags** to detect, and choose the action on a match. On a model or model provider service, you can select **block** or **redact**. On an MCP service, you can select **block**, **redact**, or **ask**.
7. Under **Phase**, select **Input**, **Output**, or both.
8. Set the **Rank** to control evaluation order relative to other policies on the service. See [Order of evaluation](<../service_policies/04_Order_of_evaluation.md#order-of-evaluation>).
9. Click **Create policy**.

The policy appears on the service's **Policies** tab. During the Beta, allow a short time for it to propagate before you test.
