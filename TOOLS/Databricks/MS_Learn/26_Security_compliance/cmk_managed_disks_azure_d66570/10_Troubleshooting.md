---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/cmk_managed_disks_azure_d66570/10_Troubleshooting"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-disks-azure/cmk-managed-disks-azure"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure customer-managed keys for Azure managed disks - Troubleshooting

[← Step 5: Confirm that your compute resources use your key (optional)](<09_Step_5_Confirm_that_your_compute_r.md>) · [overview ↑](<_index.md>) · section 10/10 of [Configure customer-managed keys for Azure managed disks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/10)** - Learn how to configure your own keys (customer-managed keys) for Azure managed disk encryption.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-disks-azure/cmk-managed-disks-azure](https://learn.microsoft.com/en-us/azure/databricks/security/keys/cmk-managed-disks-azure/cmk-managed-disks-azure); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Cluster fails with `KeyVaultAccessForbidden`

The issue is a cluster fails to start with the following error:

```
Cloud Provider Launch Failure: KeyVaultAccessForbidden
```

Grant the disk encryption set that is created in your workspace's managed resource group permission to access your Key Vault. Permissions needed: `GET`, `WRAPKEY`, `UNWRAPKEY`.

Re-read the subsection of [Step 4: Create or update a workspace](#create-or-update-workspace) for your deployment type and pay special attention to the Key Vault access policy update with specific permissions.

### Key parameters are missing

The issue is managed disk customer-managed key parameters are missing.

Confirm that your ARM template uses the correct API version for the `Microsoft.Databricks/workspaces` resource. The managed disk customer-managed key feature is only available with the API version equal to or higher than `2022-04-01-preview`. If you use other API versions, the workspace is created or updated, but managed disk parameters are ignored.

### Workspace update fails with `ApplicationUpdateFail`

The issue is a workspace update or patch operation fails for a managed disk enabled workspace with the following error:

```
Failed to update application: `<workspace name>`, because patch resource group failure. (Code: ApplicationUpdateFail)
```

Grant the disk encryption set access to your Key Vault, then perform workspace update operations like adding tags.

### Access policy missing

The issue is the following error:

```
ERROR CODE: BadRequest MESSAGE: Invalid value found at accessPolicies[14].ObjectId: <objectId>
```

The access policy with the above object ID is invalid in your Key Vault. You have to remove it in order to add new access policies to your Key Vault.

### Lost keys are unrecoverable

Lost keys are not recoverable. If you lose or revoke your key and can't recover it, Azure Databricks compute resources no longer work. Other functions of the workspace aren't impacted.

## Additional resources

- [Azure managed disks](https://learn.microsoft.com/en-us/azure/virtual-machines/managed-disks-overview) in the Azure documentation
- [Server-side encryption of Azure Disk Storage](https://learn.microsoft.com/en-us/azure/virtual-machines/disk-encryption) in the Azure documentation
