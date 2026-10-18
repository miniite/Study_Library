---
id: "TOOLS/Databricks/MS_Learn/25_Administration/managed_disaster_recovery/03_Configuration_prerequisites"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/managed-disaster-recovery"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Managed disaster recovery - Configuration prerequisites

[← What gets replicated](<02_What_gets_replicated.md>) · [Optional: stable URL →](<04_Optional_stable_URL.md>) · section 3/11 of [Managed disaster recovery](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/11)** - Use managed disaster recovery to replicate your Azure Databricks deployment across regions and fail over from the account console.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/managed-disaster-recovery](https://learn.microsoft.com/en-us/azure/databricks/admin/managed-disaster-recovery); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To use managed DR, ensure that the following settings and resources are configured.

| Category | Details |
| --- | --- |
| **Secondary workspace and metastore** | - A secondary workspace and Unity Catalog metastore in the secondary region, in the same Azure Databricks account and on the same cloud as your primary. - Note the following caveats when configuring your secondary:   - The secondary metastore must not contain catalogs that share names with replicated catalogs.   - For workspace asset replication, Azure Databricks deletes any existing [in-scope assets](#what-gets-replicated) in the secondary workspace when initial replication completes. Out-of-scope assets are not affected, so the secondary workspace does not need to be empty. |
| **Identity** | - Account-level [SSO](https://learn.microsoft.com/en-us/azure/databricks/security/auth/single-sign-on/) with **all workspaces** enabled, and identities synced to the account through [AIM](<../automatic_identity_management/_index.md>) or [SCIM](<../scim.md>) so users, groups, and service principals exist in both regions. - For stable URLs: a custom URL provisioned for your Azure Databricks domain (contact your account team) and account-level OAuth. |
| **Storage and data access** | - A Azure Databricks Access Connector in the secondary region with the **Storage Blob Data Contributor** role on the secondary storage accounts, added as a storage credential in the secondary workspace. - A corresponding external location and storage credential in the secondary region for each one referenced by your primary catalogs. Managed DR does not replicate external locations or storage credentials automatically. You must create them in the secondary. |
| **Networking** | - Ensure the following account-level objects are associated with both your primary and secondary workspaces: Network Connectivity Configuration (NCC), Network policy (serverless egress), Private access settings (PAS), and IP access list. - Both source and secondary storage must allow Azure Databricks serverless network access in both directions. - A Network Connectivity Configuration (NCC) in the secondary region, assigned to the secondary workspace, so serverless compute can reach storage over private endpoints. See [Configure private connectivity to Azure resources](<../../26_Security_compliance/serverless_private_link/_index.md>). - If you use [private connectivity](<../../26_Security_compliance/serverless_private_link/_index.md>) to the storage accounts that hold your source or replicated data, both the primary and secondary workspaces need private endpoints to both the primary and secondary storage accounts. Create private endpoints for both the `dfs` and `blob` sub-resources on each account. Approve them in the Azure portal. |
| **Cost and governance** | - Associate the account-level serverless usage policy (formerly serverless budget policy) with the primary and secondary workspace. |

## Enable Mission Critical on both workspaces

Enable the Mission Critical add-on on both your primary and secondary workspaces before you create a failover group. Compute usage on each workspace where you enable the add-on is billed at the Mission Critical rate. Contact your Azure Databricks account team for the current rate.

1. In the account console, click **Workspaces**, then click the workspace.
2. Click the **Add-ons** tab.
3. On the **Mission Critical** card, turn on the toggle and confirm.

Repeat for the secondary workspace.
