---
id: "TOOLS/Databricks/MS_Learn/11_Genie/mobile_admin/04_Deployment_process"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/11_Genie"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/genie-one/mobile-admin"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Administer the Genie mobile app - Deployment process

[← Understand your environment](<03_Understand_your_environment.md>) · [overview ↑](<_index.md>) · section 4/4 of [Administer the Genie mobile app](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - How to configure and deploy the Databricks Genie mobile app for your organization, including network security, authentication, MDM integration, and baseline security recommendations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/genie-one/mobile-admin](https://learn.microsoft.com/en-us/azure/databricks/genie-one/mobile-admin); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the following general steps to roll out the Genie mobile app:

1. **Prepare your workspace.** Confirm Genie Mobile is enabled at the account level. Identify the workspaces whose users you want to allow on mobile. Update workspace IP access lists with VPN egress IPs if you use a VPN.
2. **Decide the network posture.** For most enterprises, this is a per-app VPN or device tunnel. Update it to include `login.databricks.com` and your workspace domains. Validate that mobile devices can access the workspace.
3. **Update Microsoft Entra ID policies.** Ensure your mobile policy allows authentication to your workspace and enforces device posture requirements.
4. **Deploy the app.** The app is available from the Apple App Store and Google Play. If you use an MDM, add `com.databricks.one.mobile` to your MDM catalog as a managed iOS Store App or managed Google Play app, and assign it to target device groups.
5. **Pilot with a small group of users.** Walk users through app installation, VPN setup, sign-in, and opening a Genie agent. Document any errors to seed helpdesk documentation.
6. **Roll out broadly.** Communicate the installation process and any VPN requirements to users through your IT communication channels.

### IP access lists

Add the egress IPs of the network mobile devices will use to the **workspace-level** IP access list. Account-level IP access lists are not enforced on the mobile sign-in path, so they don't block mobile sign-in.

See [Configure IP access lists for workspaces](<../../26_Security_compliance/ip_access_list_workspace.md>).

### VPN and network reachability

If your workspace is only reachable through Private Link, PrivateLink, or Private Service Connect, configure a mobile VPN that covers both `login.databricks.com` and the workspace host.

### Identity provider policy

Add the Genie mobile app as an allowed client in Microsoft Entra ID with [SSO](https://learn.microsoft.com/en-us/azure/databricks/security/auth/single-sign-on/), conditional access, MFA, and device posture rules that align with your mobile strategy.

### Mobile Device Management (MDM)

Note

The Genie mobile app does not currently integrate a Mobile Application Management (MAM) SDK.

To deploy through MDM, see your MDM provider's documentation:

- Intune: [Add apps to Microsoft Intune](https://learn.microsoft.com/en-us/intune/app-management/deployment/)
- Jamf: [Deploy a mobile device app from Jamf Pro using Self Service](https://support.jamf.com/en/articles/11037671-how-to-deploy-a-mobile-device-app-from-jamf-pro-using-self-service)
- Omnissa Workspace ONE: [Workspace ONE UEM](https://docs.omnissa.com/category/Workspace_ONE_UEM)
- BlackBerry: [Managing apps](https://docs.blackberry.com/en/blackberry-uem/12.23/administration/managing-apps/managing-apps)
- Google Workspace MDM: [Manage mobile apps for your organization](https://knowledge.workspace.google.com/admin/devices/manage-mobile-apps-for-your-organization)
