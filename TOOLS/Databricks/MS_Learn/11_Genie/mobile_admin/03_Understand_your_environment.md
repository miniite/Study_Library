---
id: "TOOLS/Databricks/MS_Learn/11_Genie/mobile_admin/03_Understand_your_environment"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-one/mobile-admin"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Administer the Genie mobile app - Understand your environment

[← Baseline configuration recommendations](<02_Baseline_configuration_recommendat.md>) · [Deployment process →](<04_Deployment_process.md>) · section 3/4 of [Administer the Genie mobile app](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - How to configure and deploy the Databricks Genie mobile app for your organization, including network security, authentication, MDM integration, and baseline security recommendations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-one/mobile-admin](https://learn.microsoft.com/en-us/azure/databricks/genie-one/mobile-admin); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Workspace configuration

Before enabling the Genie mobile app, check the following workspace settings:

- **Feature enablement**: Confirm the preview is enabled before rolling out to users. See [Enable the app](<../mobile.md#enable-the-app>).
- **IP access lists**: If your workspace uses [IP access lists](<../../26_Security_compliance/ip_access_list_workspace.md>), mobile users' IP addresses must be in the list. This typically requires a VPN.

### Network access

If your workspace has an IP access list, mobile devices must connect from an allowed IP address. A VPN is the most common solution.

Per-app VPN provides the strongest isolation: only traffic from the Genie app routes through the VPN. The per-app VPN must cover both `login.databricks.com` and your workspace host.

If your workspace is accessible only through Private Link with public ingress blocked, mobile devices need a network path that terminates inside the private network. Common patterns include:

- A mobile VPN that terminates on-premises or in a VPC peered to the workspace network.
- ExpressRoute, Direct Connect, or Interconnect with mobile-network breakout through a corporate gateway and Private Link.

For more information, see [Users to Azure Databricks networking](<../../26_Security_compliance/front_end.md>).

#### iOS: Universal Links and the AASA file

On iOS, the Genie app uses Apple Universal Links to intercept links to `/one/*` on workspace hosts and `/mobile-redirect` on `login.databricks.com`. Apple validates this by fetching `https://<host>/.well-known/apple-app-site-association` from each host the first time the app sees that domain.

If your network blocks this path (for example, at a proxy that strips unauthenticated requests), Universal Link interception silently falls back to opening the workspace URL in Safari instead of in the app, and the OAuth callback to `/mobile-redirect` does not return the user to the app. Make sure this path is reachable from the device's active network the first time the app launches.

#### Per-app VPN on iOS

The login redirect on iOS opens in the system browser, not inside the app. A per-app VPN scoped only to the Genie app will not cover the sign-in window. To avoid sign-in failures:

- Cover `login.databricks.com` in the device-wide VPN, or in the per-app VPN of the system browser and the Genie app.
- Use a ZTNA or device-tunnel posture that always covers `login.databricks.com` and workspace hosts regardless of which app initiated the flow.

#### Not supported

- **Context-based ingress**: The Genie One mobile path does not currently honor account-level context-based ingress policies. If you rely on context-based ingress as an IP/VPN alternative, gate mobile users at the workspace IP access list instead.
- **TLS inspection**: The app does not pin certificates. TLS inspection proxies that present a corporate root certificate trusted by the device will work, provided your MDM delivers the corporate root to the device through the standard mechanism (Apple Configuration Profile or Android device certificate store). Certificate pinning may be added before general availability.
