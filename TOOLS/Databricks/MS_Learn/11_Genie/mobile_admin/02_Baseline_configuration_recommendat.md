---
id: "TOOLS/Databricks/MS_Learn/11_Genie/mobile_admin/02_Baseline_configuration_recommendat"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-one/mobile-admin"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Administer the Genie mobile app - Baseline configuration recommendations

[← How the Genie mobile app keeps data secure](<01_How_the_Genie_mobile_app_keeps_dat.md>) · [Understand your environment →](<03_Understand_your_environment.md>) · section 2/4 of [Administer the Genie mobile app](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - How to configure and deploy the Databricks Genie mobile app for your organization, including network security, authentication, MDM integration, and baseline security recommendations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-one/mobile-admin](https://learn.microsoft.com/en-us/azure/databricks/genie-one/mobile-admin); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Apply the following baseline security controls when deploying the Genie app. If your organization's mobile strategy is more restrictive, implement the stricter controls.

| Control | Recommended baseline |
| --- | --- |
| **Identity** | SSO with MFA |
| **Network ingress** | IP access lists enabled on the workspace. A configured method, such as VPN, for devices to connect from an allowed IP address. |
| **Workspace controls** | Genie mobile enabled at the account level. If using a VPN, ensure the VPN IPs are allowed in each workspace. |
| **Device posture** | Implement device posture checks consistent with your mobile strategy. |
| **App distribution** | Public store install (App Store or Google Play). |

Note

Per-app VPN provides the strongest network control because only traffic from the Genie app reaches the workspace. The VPN must cover both `login.databricks.com` and your workspace host.

Databricks recommends using workspace-level IP access lists to control mobile access. Account-level IP access lists are not enforced on the mobile sign-in path, so they don't block mobile sign-in.
