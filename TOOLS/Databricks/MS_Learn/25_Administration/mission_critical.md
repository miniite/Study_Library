---
id: "TOOLS/Databricks/MS_Learn/25_Administration/mission_critical"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/mission-critical"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Mission Critical add-on

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/mission-critical)

<!-- explainer:start -->
> **From Microsoft Learn** - Enable the Mission Critical workspace add-on to access managed disaster recovery and enhanced security features billed at a single compute rate.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/mission-critical](https://learn.microsoft.com/en-us/azure/databricks/admin/mission-critical); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Mission Critical is a workspace-level add-on that bundles [managed disaster recovery](<managed_disaster_recovery/_index.md>) (DR) with [Enhanced Security and Compliance](<../26_Security_compliance/enhanced_security_compliance/_index.md>) (ESC) features. Enabling the add-on on a workspace makes the bundled features available on that workspace and bills its compute usage at the Mission Critical rate. For pricing, see [Platform add-ons pricing](https://www.databricks.com/product/pricing/platform-addons).

Important

Managed DR is gated. Before you enable Mission Critical, enable managed DR for your account so that you can fully leverage add-on capabilities. If you enable Mission Critical without managed DR enabled, you are billed for Mission Critical without the ability to use DR. The Mission Critical UI prompts you to enable managed DR before you turn on the add-on. Contact your Azure Databricks account team to enable managed DR.

## What is included

Enabling the Mission Critical add-on on a workspace unlocks the following features. After you enable the add-on, you still configure each feature in its own location.

| Feature | Where to configure |
| --- | --- |
| Managed disaster recovery | [Managed disaster recovery](<managed_disaster_recovery/_index.md>) |
| Compliance security profile (CSP) | [Enhanced security and compliance](<../26_Security_compliance/enhanced_security_compliance/_index.md>) |
| Enhanced security monitoring (ESM, classic compute only) | [Enhanced security monitoring](<../26_Security_compliance/enhanced_security_monitoring/_index.md>) |
| Automatic cluster update (ACU, classic compute only) | [Automatic cluster update](<automatic_cluster_update.md>) |

ESC features are included in Mission Critical at no extra charge. If you already use ESC on a workspace, enabling Mission Critical will retain your ESC configurations. In this case, Azure Databricks bills you for Mission Critical, not for ESC.

## Requirements

- A workspace on the [Premium plan](https://databricks.com/product/pricing/platform-addons).

- The account admin role. Only account admins can change the Mission Critical toggle.

## Enable Mission Critical on a workspace

1. In the account console, click **Workspaces**.
2. Click the workspace where you want to enable the add-on.
3. Click the **Add-ons** tab.
4. On the **Mission Critical** card, turn on the toggle.
5. Confirm the change.
6. Configure relevant features. See [Managed disaster recovery](<managed_disaster_recovery/_index.md>) and [Configure enhanced security and compliance settings](<../26_Security_compliance/enhanced_security_compliance/_index.md>).

To use managed DR, repeat these steps on the secondary workspace before you create a failover group. For end-to-end DR setup, including how to create and manage failover groups, see [Managed disaster recovery](<managed_disaster_recovery/_index.md>).

## Disable Mission Critical on a workspace

Before you disable Mission Critical, if managed DR is active on the workspace, stop replication first. You can't turn off Mission Critical while any failover group on the workspace is active. Delete the relevant failover group, then continue.

1. In the account console, click **Workspaces**, then click the workspace.
2. Click the **Add-ons** tab.
3. On the **Mission Critical** card, turn off the toggle.

After you turn off Mission Critical, the workspace stops being billed at the Mission Critical rate. Any ESC features you configured on the workspace remain in place, and Azure Databricks continues to bill them as part of the ESC add-on.

Warning

If the Compliance security profile (CSP) is enabled on the workspace with compliance standards selected, the workspace is permanently kept on CSP after you turn off Mission Critical and can't be moved off the ESC add-on. CSP is a one-way setting. For more, see [Configure enhanced security and compliance settings](<../26_Security_compliance/enhanced_security_compliance/_index.md>).
