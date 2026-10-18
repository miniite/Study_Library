---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/architecture/01_Identity_and_access_controls"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/data-exfiltration-protection/architecture"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Data exfiltration protection architecture - Identity and access controls

[← overview](<_index.md>) · [Data governance controls →](<02_Data_governance_controls.md>) · section 1/5 of [Data exfiltration protection architecture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - End-to-end AWS and Azure reference architectures that implement network-level data exfiltration protection for Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/data-exfiltration-protection/architecture](https://learn.microsoft.com/en-us/azure/databricks/security/network/data-exfiltration-protection/architecture); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Identity-based controls are the first line of defense against data exfiltration. Without strong authentication and trusted access, weak identity undermines network-level controls.

![User shield icon.](<../../_media/usershieldicon_33a6d9_126c24.svg>) **Unified login with SSO**

Apply single sign-on (SSO) across all workspaces in the Azure Databricks account using unified login. This ensures users authenticate through your corporate identity provider rather than using personal accounts or non-SSO methods.

Enable multifactor authentication (MFA) within your identity provider for an additional layer of verification.

See [Authentication and access control](<../auth.md>).

![User group icon.](<../../_media/usergroupicon_2cd918_ad06fc.svg>) **Automated identity management**

Implement SCIM provisioning to automate user lifecycle management. This ensures that former employees are automatically de-provisioned and cannot access workspaces after departure.

See [Sync users and groups from Microsoft Entra ID using SCIM](<../../25_Administration/scim.md>).

![Globe icon.](<../../_media/globeicon_ff1cf4_ee5522.svg>) **Network access controls**

Restrict workspace and account console access to trusted networks:

- **Account-level IP access lists**: Control access to the account console. See [Configure IP access lists for the account console](<../ip_access_list_account.md>).
- **Workspace-level IP access lists**: Control access to individual workspaces. See [Configure IP access lists for workspaces](<../ip_access_list_workspace.md>).
- **Private connectivity**: Use inbound Private Link to eliminate public workspace access entirely. See [Configure inbound Private Link for workspaces](<../front_end_private_connect/_index.md>).
