---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/customer_managed_keys"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/customer-managed-keys"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Customer-managed keys for Lakebase

**Learn page** · `feature-guide` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/customer-managed-keys)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how customer-managed keys (CMK) encrypt Lakebase project data at rest using your own cloud KMS key.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/customer-managed-keys](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/customer-managed-keys); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Customer-managed keys (CMK) let you encrypt Lakebase project data at rest (stored data) using a key that your organization owns and manages in your cloud key management service (KMS). This gives your organization full sovereignty over its encryption and helps meet regulatory and compliance requirements: revoking the key revokes all access to data.

## Requirements

This section applies to workspace admins who want to enable CMK for Lakebase.

- The workspace must be on the [Premium plan](https://databricks.com/product/pricing/platform-addons).
- CMK applies only to new Lakebase projects created after Lakebase CMK support became available in your region. Projects created before that do not support CMK. Check **Customer-managed keys** in your project settings to see the status for any project.

## Enable CMK for Lakebase

Workspace admins enable CMK for Lakebase at the workspace level, not per project. Once enabled, every new Lakebase project on that workspace is automatically encrypted with your key. Existing projects may or may not become managed by the CMK, depending on when they were created. See [Check encryption status](#check-status) to see the status for any project.

Lakebase uses the **Managed services** use case. Select this when creating your encryption key configuration in the Account Console.

| Resource | Description |
| --- | --- |
| [Enable customer-managed keys for managed services](<../26_Security_compliance/customer_managed_key_managed_services_azure/_index.md>) | Full setup walkthrough using Azure Key Vault software keys. |
| [Enable HSM customer-managed keys for managed services](<../26_Security_compliance/cmk_hsm_managed_services_azure.md>) | Full setup walkthrough using Azure Key Vault HSM keys. |

## Check encryption status

As a Lakebase user, you don't configure CMK directly. To check if your project is currently encrypted by a CMK:

1. Click the ![App icon.](<../_media/appicon_0c97af_b070cd.svg>) app switcher in the top right corner of your workspace to open the Lakebase App.
2. Select your project.
3. Click **Settings** in the left sidebar.
4. Under **Customer-managed keys**, check the status card.

![Customer-managed keys status card showing Active status](<../_media/cmk_active_c39586_16cd9d.png>)

The status card shows one of the following:

| Status | What it means |
| --- | --- |
| **Active** | Your project is encrypted with a customer-managed key. No action needed. |
| **Not configured** | No customer-managed key is configured on this workspace. If your organization requires CMK, contact your workspace admin. |
| **Not supported** | This project was created before customer-managed keys were available in this region and is not encrypted with a CMK. |
| **Key unreachable** | The customer-managed workspace encryption key is no longer accessible. Your project is unavailable. Contact your workspace admin to restore KMS access. See [Key revocation](#key-revocation). |

Note

You can't convert a project with a **Not supported** status to use a customer-managed key in place. If you need CMK for that data, create a new Lakebase project (which is CMK-managed when a key is configured on the workspace) and migrate your data into it.

## Key rotation

When your workspace admin rotates the key in your cloud KMS, Lakebase projects are not affected. Projects remain accessible with no downtime or action required.

## Key revocation

If the customer-managed key is revoked, deleted, or its permissions are changed so that Azure Databricks can no longer access it:

- All CMK-managed Lakebase projects on the workspace become unavailable. Projects with a **Not supported** status are not managed by the key and remain available. See [Check encryption status](#check-status) to confirm whether a project is managed by the CMK.
- Running compute instances for CMK-supported projects are stopped.
- New projects cannot be created.
- A banner appears in the Lakebase console: **Database projects unavailable due to key access issue**.

To restore access, a workspace admin must re-enable the key or restore its permissions in your cloud KMS. After the key is accessible again, allow some time for the change to propagate before restarting your compute instances and accessing your projects.

Important

Key revocation affects all Azure Databricks resources on the workspace that use the managed services key, not just Lakebase projects. For more information about customer-managed keys, see [Customer-managed keys for encryption](<../26_Security_compliance/customer_managed_keys.md>).
